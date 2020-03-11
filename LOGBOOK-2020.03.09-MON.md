# 1. 준비

local 스테이지에 MySQL의 띄운다.

```bash
# CHDIR: ${BYFS_PATH}/django

$ docker-compose up -d
```

어제 밤에 삭제하였던 인프라를 다시 만든다.

```bash
# CHDIR: ${BYFS_PATH}/terraform/common

$ terraform apply

# CHDIR: ${BYFS_PATH}/terraform/develop

$ terraform select dev
$ TF_VAR_mysql_username=**** TF_VAR_mysql_password=**** terraform apply -var-file=dev.tfvars
```

데이터베이스를 초기화 한다.

```bash
# CHDIR: ${BYFS_PATH}/django

$ tee .env << EOF
BYFS_DEV_DB_NAME=dev
BYFS_DEV_DB_HOST=byfs-dev.db.ghilbut.com
BYFS_DEV_DB_PORT=3306
BYFS_DEV_DB_USER=********
BYFS_DEV_DB_PASSWORD=********
EOF

$ pipenv run ./src/manage.py migrate --settings=byfs.settings.dev
$ pipenv run ./src/manage.py createsuperuser --settings=byfs.settings.dev
Username (leave blank to use 'ghilbut'): ↵
Email address: ↵
Password: ********↵
Password (again): ********↵
Superuser created successfully.
```


# 2. Github Actions를 위한 workflow를 작성한다.

## 이미 존재하는 이미지로 배포하는 것까지만 우선 작성한다.

[[Issue #10] Deploy Django with Github Actions](../../issues/10)

Github Actions는 ***${REPOPATH}/.github/workflows*** 하위의 ***yaml*** 파일들에 반응한다. 그래서 이에 대응하는 디렉토리와 파일들을 만든다.

```bash
# CHDIR: ${BYFS_PATH}/

$ mkdir -p .github/workflows
$ touch .github/workflows/deploy-dev-django.yml
```

Github의 Secrets에 아래의 이름으로 AWS 키들을 등록한다.
* BYFS_AWS_ACCESS_KEY_ID
* BYFS_AWS_SECRET_ACCESS_KEY
* BYFS_AWS_REGION

## AWS Secret Manager를 사용한다.

[[Issue #17] Make secrets for django with Terraform](../../issues/17)

배포 워크플로우를 작성하다 보니, 데이터베이스를 위한 환경변수들의 보안에 대한 문제가 보인다.
소스파일에 해당 내용들이 직접적으로 기입되지 않도록 할 필요가 있다.
Task Definitions의 secrets 필드를 이용하면, 동적으로 Secret Manager에서 값을 얻어올 수 있다.

저녁 약속이 있어 작업을 중지한다.

# 3. 마무리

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