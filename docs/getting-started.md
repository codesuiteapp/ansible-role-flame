# Flame 설치와 첫 실행

## 1. 실습 환경 준비

Linux 또는 WSL Ubuntu의 Bash에서 Git과 Python 3.12, venv를 사용합니다. SSH로 접속할 일회용 Linux VM에는 Python 3와 sudo 권한이 필요합니다. Docker Engine과 Compose v2 플러그인을 VM에 미리 설치하고 게시 포트는 실습망에서만 접근하도록 제한하세요.

관리 암호는 Vault에 저장합니다. 대시보드가 외부에 노출되지 않도록 5005 포트의 접근 범위를 제한합니다.

[의존성](../meta/main.yml)에 따라 User role도 받습니다. 새 VM에서 계정과 그룹 rolelab, UID 23145가 사용 중이 아닌지 확인하세요. 기존 계정과 그룹을 사용하면 아래 예제에서 create_user를 false로 바꾸고 이름을 맞춥니다.

```bash
mkdir -p ~/role-labs/flame/roles
cd ~/role-labs/flame
python3 -m venv .venv
source .venv/bin/activate
python -m pip install 'ansible==9.13.0' requests
git clone https://github.com/codesuiteapp/ansible-role-flame.git roles/codesuiteapp.flame
git clone https://github.com/codesuiteapp/ansible-role-user.git roles/codesuiteapp.user
```

기존 작업 폴더를 쓰려면 위 복제 명령 대신 `ln -s /absolute/path/ansible-role-flame roles/codesuiteapp.flame`처럼 연결합니다. 아래 명령은 계속 실습 폴더에서 실행합니다.

## 2. 대상과 플레이북 지정

`inventory.ini`에 테스트 VM 한 대를 등록합니다. 문서용 주소와 SSH 사용자 이름을 바꾸세요.

```ini
[lab]
node1 ansible_host=192.0.2.10 ansible_user=ubuntu
```

`site.yml`에 다음 내용을 저장합니다.

```yaml
---
- name: Test ansible-role-flame on an isolated host
  hosts: lab
  become: true
  vars:
    create_user: true
    adm_user: rolelab
    adm_group: rolelab
    adm_uid: 23145
    grant_passwordless_sudo: false
    flame_port: 5005
    flame_password: "{{ vault_flame_password }}"
  roles:
    - codesuiteapp.flame
```

`ansible-vault create secrets.yml`을 실행하고 편집기에서 아래 예시 값을 새 실습용 암호로 교체합니다. 평문 파일과 Vault 해제 암호를 Git에 추가하지 마세요.

```yaml
vault_flame_password: "<replace-with-lab-password>"
```

## 3. 대상 확인 후 적용

목록에 node1만 있고 ping 결과가 pong인지 확인합니다. 마지막 명령이 실제 VM을 변경합니다. sudo 암호가 필요하면 권한 상승 명령에 `-K`를 추가합니다.

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --list-hosts
ansible lab -i inventory.ini -m ansible.builtin.ping
ansible lab -i inventory.ini -b -m ansible.builtin.command -a 'docker compose version'
ansible-playbook -i inventory.ini site.yml --limit node1 -e @secrets.yml --ask-vault-pass
```

## 4. 결과 확인

테스트 VM의 Bash에서 확인합니다.

```bash
sudo docker compose --project-directory /app/flame-docker config --quiet
sudo docker compose --project-directory /app/flame-docker ps
curl -I http://127.0.0.1:5005/
```

대시보드가 응답하는지와 재시작 후 기존 링크가 남는지 확인합니다.

제어 머신에서 같은 적용 명령을 다시 실행해 `failed=0`과 `unreachable=0`을 확인합니다. 설정이 같고 서비스가 정상 실행 중이면 컨테이너 ID가 유지되어야 합니다. [문제 해결](troubleshooting.md)에서 변경이 반복되는 원인을 확인하세요.

[README로 돌아가기](../README.md)
