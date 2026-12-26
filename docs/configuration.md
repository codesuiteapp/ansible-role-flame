# Flame 설정

[시작 가이드](getting-started.md)의 `site.yml`에서 `vars` 아래 값을 조정합니다. 서로 다른 서비스를 같은 호스트에 배포할 때는 이미지와 경로, 네트워크 변수를 role별로 분리하세요.

| 변수 | 기본값 또는 입력 조건 | 동작 |
| --- | --- | --- |
| `flame_port` | 5005 | 호스트에 게시하는 포트입니다. |
| `flame_home` | /app/flame-docker | Compose 프로젝트 경로입니다. |
| `flame_image` / `flame_ver` | pawelmalak/flame / latest | 배포 전에 검증한 이미지 태그를 고정하세요. |
| `use_dkr_net` / `dkr_network` | false / devops_net | 활성화 시 기존 외부 네트워크에 연결합니다. |
| `flame_password` | 별도 지정 | Compose의 PASSWORD 환경 변수에 전달됩니다. 배포 파일과 백업 접근을 제한하세요. |
| `flame_data` | /data/flame | 컨테이너의 /app/data에 연결합니다. |
| `use_traefik` / `flame_domain` | false / 미정의 | 라우팅을 활성화하면 flame_domain을 함께 지정합니다. |

외부 네트워크를 사용하려면 먼저 [Docker role](https://github.com/codesuiteapp/ansible-role-docker)에서 네트워크를 생성하세요. 대상 VM에서 `sudo docker network inspect devops_net`으로 확인합니다.

[기본 변수](../defaults/main.yml) · [Compose 템플릿](../templates/docker-compose.yml.j2)

[README로 돌아가기](../README.md)
