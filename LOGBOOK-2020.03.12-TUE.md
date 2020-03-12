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

[[Issue #10] Deploy Django with Github Actions](../../issues/10)  
[[Issue #17] Make secrets for django with Terraform](../../issues/17)


# 3. Github Actions에서 Docker image를 빌드하고, ECR로 푸시한 후 ECS에서 ECR의 이미지를 사용하도록 한다.
[[Issue #14] Deploy Djnago with ECR on Github Actions](../../issues/14)

## Github Actions에서 이미지를 만들어 Docker Hub에 업로드 후 이를 이용하여 배포한다.
[[Issue #22] Github Actions can build docker image and push to docker hub](../../issues/22)

## ECR을 만든다.
[[Issue #20] Create ECR](../../issues/20)

## Github Actions에서 도커 이미지를 빌드하고, 이를 푸시한다.
[[Issue #21] Make pushable to ECR from Github Actions](../../issues/21)

## ECS에서 ECR의 이미지를 사용하도록 수정한다.


# 4. 마무리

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