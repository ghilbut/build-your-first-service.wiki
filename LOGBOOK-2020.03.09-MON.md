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

여기에서는 이미 있는 이미지를 배포하는 것까지만 우선 작성한다.