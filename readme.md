# Azure 인프라 구성 템플릿

새 환경에 Terraform을 적용하려면 상태 파일을 보관할 곳이 먼저 필요했습니다. GitHub Actions에서 Azure에 접속하려면 어떤 저장소의 어느 브랜치까지 허용할지도 정해야 했습니다.

이 과정을 환경마다 반복하다 보니, 처음 한 번 준비할 것과 이후에도 따로 변경할 것이 보였습니다. 상태 저장소는 Azure CLI로 만들고, GitHub 인증과 구독 정책은 각각의 Terraform 스택에서 관리하도록 나눴습니다.

[상태 저장소](scripts/bootstrap/bootstrap-state-storage.sh) / [GitHub 인증](platform/identity/02-identity-federation/main.tf) / [구독 정책](platform/management/03-policy-governance/main.tf) / [CI](.github/workflows/platform-bootstrap-ci.yml)

## 배포 브랜치를 하나 더 허용한다면

기본 설정에서는 `main` 브랜치만 인증 대상으로 둡니다. 같은 저장소의 `release` 브랜치에서도 Azure 로그인이 필요하다면 [인증 스택의 입력값](platform/identity/02-identity-federation/terraform.tfvars.example)을 다음과 같이 바꿉니다.

```hcl
default_branch             = "main"
additional_github_branches = ["release"]
```

[인증 스택](platform/identity/02-identity-federation/main.tf)은 브랜치마다 GitHub OIDC 토큰의 `subject`와 일치하는 연합 자격 증명을 정의합니다. 위 예시에서는 기존 `main` 설정을 유지하고 `release`에 해당하는 자격 증명을 추가합니다.

이때 허용 리전이나 필수 태그를 다시 검토할 이유는 없습니다. 두 스택이 같은 Blob 컨테이너를 쓰더라도 아래처럼 상태 파일의 키를 나눠 두면 인증 스택에서만 변경 계획을 확인할 수 있습니다.

- 인증 스택은 `platform/identity/02-identity-federation.tfstate`를 사용합니다.
- 정책 스택은 `platform/management/03-policy-governance.tfstate`를 사용합니다.

키는 각 스택의 `backend.hcl`에 직접 지정합니다. 위 경로는 예시입니다.

## 새 환경을 준비하는 순서

### 1. 상태 파일을 보관할 저장소 만들기

[개발 환경 설정 예시](scripts/bootstrap/env/bootstrap-state.dev.env.example)를 복사해 리소스 그룹과 리전, 스토리지 계정 이름을 정합니다. 스테이징과 운영도 [별도 설정 파일](scripts/bootstrap/env)을 사용합니다.

[Azure CLI 스크립트](scripts/bootstrap/bootstrap-state-storage.sh)는 스토리지 계정이 이미 있으면 생성을 건너뜁니다. 이어서 Blob 버전 관리를 켜고 컨테이너를 준비한 뒤, 각 스택의 백엔드 설정에 쓸 값을 출력합니다. [인증 스택의 설정 예시](platform/identity/02-identity-federation/backend.hcl.example)에서 필요한 항목을 볼 수 있습니다.

### 2. GitHub Actions가 사용할 권한 정하기

OIDC로 로그인할 수 있는 브랜치를 정한 뒤에는 그 작업이 Azure에서 어디까지 접근할 수 있는지 정합니다. [권한 설정](platform/identity/02-identity-federation/variables.tf)에서 두 범위를 따로 다룹니다.

- 구독에 부여하는 역할은 기본값이 `Contributor`입니다. 구독 전체에 역할을 부여할 필요가 없으면 `enable_subscription_role_assignment`를 `false`로 설정합니다.
- 상태 저장소의 리소스 그룹과 계정 이름을 모두 지정하면 해당 스토리지 계정에 `Storage Blob Data Contributor` 역할을 부여하도록 구성했습니다.

### 3. 리소스를 만들 때 지킬 조건 정하기

[정책 스택](platform/management/03-policy-governance/main.tf)에서는 Azure 기본 제공 정책 두 개를 사용합니다. [예시 설정](platform/management/03-policy-governance/terraform.tfvars.example)은 리소스 그룹에 `environment` 태그를 요구하고, 허용 리전을 `koreacentral`로 지정합니다. 허용 리전 목록이 비어 있으면 이 스택에서 리전 제한 정책을 할당하지 않습니다.

**적용 전 확인할 점**

현재 [공급자 설정](platform/management/03-policy-governance/providers.tf)과 정책 할당에 동일한 `var.subscription_id`를 전달합니다. 예시 입력값은 구독 UUID이고, [AzureRM 4.69.0의 정책 할당](https://github.com/hashicorp/terraform-provider-azurerm/blob/v4.69.0/website/docs/r/subscription_policy_assignment.html.markdown)에는 `/subscriptions/<UUID>` 형태의 리소스 ID가 필요합니다. 실제 적용 전 두 정책 할당의 `subscription_id`를 확인하세요. [인증 스택](platform/identity/02-identity-federation/main.tf)에서 사용한 `data.azurerm_subscription.current.id`를 정책 스택에도 선언해 참조할 수 있습니다.

## Azure에 접속하지 않고 코드 확인하기

저장소 루트에서 [Terraform 1.14.9](.terraform-version)와 Make로 실행합니다. 처음 실행할 때는 공급자 패키지를 내려받을 수 있어야 합니다.

```sh
make fmt-check
make validate STACK=platform/identity/02-identity-federation
make validate STACK=platform/management/03-policy-governance
make validate STACK=stacks/_stack-template
```

[Makefile](Makefile)의 검증 명령은 `terraform init -backend=false`로 초기화한 뒤 `terraform validate`를 실행합니다. [GitHub Actions](.github/workflows/platform-bootstrap-ci.yml)에서도 관련 경로를 수정한 PR과 `main` 브랜치 푸시마다 같은 세 디렉터리를 검사합니다.

실제 Azure 로그인은 워크플로를 수동으로 실행할 때만 확인합니다. 자동 검사에는 `plan`이나 `apply`가 포함되지 않습니다.

## 구현 범위

현재 실행 코드는 상태 저장소를 준비하는 스크립트와 인증, 정책 두 스택입니다. [새 스택용 템플릿](stacks/_stack-template)은 백엔드와 입력값을 설정한 뒤 예제 리소스를 교체해서 사용합니다.

네트워크와 VMSS, 모니터링을 어떻게 나눌지는 [전체 설계](docs/architecture.md), [스택 간 의존 관계](docs/layer-dependency.md), [관측성 설계](docs/observability.md)에 정리했습니다. [초기 디렉터리 구상 원문](https://github.com/kokoavailable/azure-infra-template/blob/3cedf58fb1c2b0b89ba7b0b086a403deec82f9cb/readme.md?plain=1)에는 이후 확장하려던 구성까지 담겨 있습니다.
