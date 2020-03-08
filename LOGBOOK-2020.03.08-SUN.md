# 1. 준비

## local 스테이지에 MySQL의 띄운다.

```bash
# CHDIR: ${BYFS_PATH}/django

$ docker-compose up -d
```

## 어제 밤에 삭제하였던 인프라를 다시 만든다.

```bash
# CHDIR: ${BYFS_PATH}/terraform/common

$ terraform apply

# CHDIR: ${BYFS_PATH}/terraform/develop

$ terraform select dev
$ TF_VAR_mysql_username=**** TF_VAR_mysql_password=**** terraform apply -var-file=dev.tfvars
```

**주의**:  
common 환경에서 테라폼 IAM에 권한을 부여하는 블록이 있는데, 이 부분의 적용 속도가 느려서 최초 실행시 명령이 실패한다.
잠시 기다렸다가 다시 시도하면, 적용이 성공한다.


# 2. Django의 설정을 local 스테이지와 dev 스테이지로 분리한다.

스테이지를 분리한 후 각기 다른 스테이지의 MySQL 데이터베이스를 마이그레이션 한다.

## 설정을 분리한다.

* before
  ```text
  build-your-first-service
    │
    └ django
        └ src
            └ byfs
                └ settings.py
  ```
* after
  ```text
  build-your-first-service
    │
    └ django
        └ src
            └ byfs
                └ settings
                    ├ __init__.py
                    ├ base.py
                    ├ dev.py
                    └ local.py
  ```

## 먼저 lacal 스테이지를 마이그레이션 한다.

```bash
# CHDIR: ${BYFS_PATH}/django

$ pipenv run ./src/manage.py makemigrations --settings=byfs.settings.local
$ pipenv run ./src/manage.py migrate --settings=byfs.settings.local
```

local 스테이지의 데이터베이스를 밤새 중지 했더라도, 데이터 파일은 호스트 파일 시스템에 저장되었기 때문에 
별도의 마이그레이션이 일어나지 않는 것을 알 수 있다. 슈퍼유저도 다시 만들지 않아도 된다.

## 다음으로 dev 스테이지를 마이그레이션 한다.

```bash
# CHDIR: ${BYFS_PATH}/django

$ pipenv run ./src/manage.py makemigrations --settings=byfs.settings.dev
$ pipenv run ./src/manage.py migrate --settings=byfs.settings.dev
System check identified some issues:

WARNINGS:
?: (mysql.W002) MySQL Strict Mode is not set for database connection 'default'
	HINT: MySQL's Strict Mode fixes many data integrity problems in MySQL, such as data truncation upon insertion, by escalating warnings into errors. It is strongly recommended you activate it. See: https://docs.djangoproject.com/en/3.0/ref/databases/#mysql-sql-mode
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying admin.0003_logentry_add_action_flag_choices... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying auth.0009_alter_user_last_name_max_length... OK
  Applying auth.0010_alter_group_name_max_length... OK
  Applying auth.0011_update_proxy_permissions... OK
  Applying sessions.0001_initial... OK
```

AWS RDS의 MySQL5.7을 마이그레이션 하니 위와 같이 경고(WARNINGS)가 나타났다. HINT의 내용을 참고하여 OPTIONS를 설정하니 경고가 사라졌다.

***상기 옵션이 무엇을 뜻하는지 시간이 날 때 알아보면 좋을 것 같다.***

dev 스테이지의 데이터베이스는 새로 만들어졌으므로 슈퍼유저를 추가한다.

```bash
# CHDIR: ${BYFS_PATH}/django

$ pipenv run ./src/manage.py createsuperuser --settings=byfs.settings.dev
Username (leave blank to use 'ghilbut'): ↵
Email address: ↵
Password: ********↵
Password (again): ********↵
Superuser created successfully.
```

Django 서버가 동작하는지 확인한다.

```bash
# CHDIR: ${BYFS_PATH}/django

$ pipenv run ./src/manage.py runserver 0:8000 --settings=byfs.settings.dev
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
March 08, 2020 - 06:21:51
Django version 3.0.4, using settings 'byfs.settings.dev'
Starting development server at http://0:8000/
Quit the server with CONTROL-C.
```

브라우저에서 http://localhost:8000으로 접속되는 것을 확인한다.
브라우저에서 http://localhost:8000/admin 페이지를 통해 앞서 만들었던 슈퍼유저로 로그인 되는 것을 확인한다.

local stage가 아닌 AWS의 MySQL을 사용한건지 데이터베이스 도구로 확인하면 좋다.  
(나는 JetBrains 사의 DataGrip을 사용한다.)

# 3. Django의 도커 이미지를 만든다.

도코 이미지를 만든 후 AWS ECS Fargate에 배포하기 위해 일반적으로 ECR과의 연계하는 예시가 많다.
그러나 ECS 자체 설정만으로도 복잡한 단계를 밟아야 하기 때문에, ECS와 ECR을 동시에 하는 것 보다는
둘을 분리하여 진행하는 것이 효과적이라고 본다. 따라서, 우선은 도커 허브에 public하게 배포한다.

**Uvicorn(Asgi)을 추가한다.**

```bash
# CHDIR: ${BYFS_PATH}/django

$ pipenv install uvicorn~=0.11.3
...
```

**도커 이미지를 만든다.**

```bash
# CHDIR: ${BYFS}/django

$ docker build -t ghilbut/byfs .
...
Successfully built ************
Successfully tagged ghilbut/byfs:latest
```

**동작을 확인한다.**
```bash
# CHDIR: ${BYFS_PATH}/django

# run with development server
$ docker run -it --rm \
  -e BYFS_DEV_DB_NAME=dev \
  -e BYFS_DEV_DB_HOST=byfs-dev.db.ghilbut.com \
  -e BYFS_DEV_DB_PORT=3306 \
  -e BYFS_DEV_DB_USER=**** \
  -e BYFS_DEV_DB_PASSWORD=**** \
  -p 8000:8000 \
  ghilbut/byfs \
  ./manage.py runserver 0:8000 --settings=byfs.settings.dev
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
March 08, 2020 - 08:02:56
Django version 3.0.4, using settings 'byfs.settings.dev'
Starting development server at http://0:8000/
Quit the server with CONTROL-C.
...

# run with uvicorn
$ docker run -it --rm \
  -e BYFS_DEV_DB_NAME=dev \
  -e BYFS_DEV_DB_HOST=byfs-dev.db.ghilbut.com \
  -e BYFS_DEV_DB_PORT=3306 \
  -e BYFS_DEV_DB_USER=**** \
  -e BYFS_DEV_DB_PASSWORD=**** \
  -e DJANGO_SETTINGS_MODULE=byfs.settings.dev \
  -p 8000:8000 \
  ghilbut/byfs
INFO:     Started server process [1]
INFO:     Waiting for application startup.
INFO:     ASGI 'lifespan' protocol appears unsupported.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0:8000 (Press CTRL+C to quit)
...
^C
INFO:     Shutting down
INFO:     Finished server process [1]
```

**도커 허브에 업로드한다.**

```bash
$ docker push ghilbut/byfs
```

# 4. Django를 위한 AWS ECS Fargate 환경을 만든다.

**AWS의 공유 자원을 추가한다.**

공용으로 사용할 ALB를 추가한다. ALB는 리스닝 룰에 따라 매우 다양한 서비스를 하나의 ALB에 붙일 수 있다.
release 환경을 제외한 모든 내부 환경은 하나의 ALB를 사용하도록 한다.

```bash
# CHDIR: ${BYFS_PATH}/terraform/environments/common

$ terraform apply
```

**AWS의 dev 스테이지에 ECS와 부가 서비스를 추가한다.**

ECS를 이용하여 하나의 서비스를 구동하기 위해서는 상당히 다양한 구성 요소가 필요하다.
원칙적으로 풀세트에는 로그&메트릭 모니터링과 오토스케일 등이 포함되고, ECR을 이용한여 private 저장소에서 도커 이미지를 서비스 해야하나
아직 private 망을 구성하지 않았기에 도커 허브에서 public으로 이미지를 노출하고
개발환경 역시 공중망에 일시적으로 노출하도록 한다.
어짜피, 금전적인 이유로 매일 셧다운 시키니 공중망에 노출된다고 문제 될 것은 없다.

```bash
# CHDIR: ${BYFS_PATH}/terraform/environments/develop

$ TF_VAR_mysql_username=byfs-dev TF_VAR_mysql_password=byfs-dev-pw terraform apply -var-file=dev.tfvars
```

# 5. 마무리

**AWS의 dev 스테이지를 제거한다.**

```bash
# CHDIR: ${BYFS_PATH}/terraform/environments/develop

$ TF_VAR_mysql_username=byfs-dev TF_VAR_mysql_password=byfs-dev-pw terraform destroy -var-file=dev.tfvars
```

**AWS의 공유 자원들을 제거한다.**

```bash
# CHDIR: ${BYFS_PATH}/terraform/environments/common

$ terraform destroy
```

**local 스테이지의 MySQL을 제거한다.**

```bash
# CHDIR: ${BYFS_PATH}/django

$ docker-compose down
```