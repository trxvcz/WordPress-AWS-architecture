# WordPress AWS Architecture

Projekt wdraża wielowarstwową architekturę WordPressa w AWS za pomocą Terraform. Infrastruktura obejmuje publiczne i prywatne podsieci, dwie instancje NAT, Application Load Balancer, Auto Scaling Group, Amazon Aurora MySQL, Amazon EFS oraz dwa serwery bastion.

## Architektura

```mermaid
flowchart LR
    user["Użytkownik"] -->|HTTP :80| alb["Application Load Balancer"]
    admin["Administrator"] -->|SSH :22| nlb["Network Load Balancer"]

    subgraph vpc["VPC 10.1.0.0/16"]
        subgraph public["Podsieci publiczne"]
            igw["Internet Gateway"]
            natA["NAT A"]
            natB["NAT B"]
            alb
            nlb
        end

        subgraph private["Podsieci prywatne"]
            bastionA["Bastion A"]
            bastionB["Bastion B"]
            asg["WordPress Auto Scaling Group"]
            efs["Amazon EFS"]
            aurora["Amazon Aurora MySQL"]
        end
    end

    nlb --> bastionA
    nlb --> bastionB
    alb --> asg
    asg -->|MySQL :3306| aurora
    asg -->|EFS TLS :2049| efs
    asg --> natA
    asg --> natB
    igw --> alb
    igw --> nlb
```

## Zaimplementowane zasoby

- VPC `10.1.0.0/16` z dwiema publicznymi i dwiema prywatnymi podsieciami.
- Internet Gateway oraz dwie instancje EC2 pełniące rolę NAT.
- Application Load Balancer kierujący ruch HTTP do grupy WordPress.
- Auto Scaling Group dla instancji WordPress z polityką skalowania CPU.
- Network Load Balancer obsługujący dostęp SSH do serwerów bastion.
- Amazon Aurora MySQL 8.0 w podsieciach prywatnych.
- Szyfrowany Amazon EFS dla współdzielonych plików WordPress.
- Grupy zabezpieczeń ograniczające ruch między warstwami.

## Wymagania

- Terraform >= 1.0
- AWS CLI skonfigurowane z prawami do tworzenia zasobów AWS
- Konto AWS z możliwością tworzenia EC2, EFS, RDS/Aurora, ELB i VPC
- Klucz EC2 o nazwie `vockey` w regionie wdrożenia
- Istniejący AMI WordPress skonfigurowany jako `wp_ami_id`

## Wdrożenie

### 1. Konfiguracja zmiennych

Domyślne ustawienia znajdują się w `terraform/terraform.tfvars`:

```hcl
aws_region  = "us-east-1"
environment = "TEST"
wp_ami_id   = "ami-0f44c6a5268938774"
```

Dostępne wartości środowiska:

| Środowisko | Typ EC2 aplikacji | Aurora Multi-AZ | Min. / max. instancji |
| --- | --- | --- | --- |
| `TEST` | `t3.micro` | Nie | 1 / 3 |
| `DEVELOPER` | `t3.small` | Nie | 2 / 3 |
| `PRODUCTION` | `t3.medium` | Tak | 2 / 6 |

Hasło bazy danych nie powinno być trzymane bezpośrednio w plikach źródłowych. Przed wdrożeniem produkcyjnym przenieś go do zmiennej środowiskowej lub mechanizmu zarządzania sekretami i usuń domyślną wartość.

Terraform może pobrać hasło ze zmiennej środowiskowej `TF_VAR_db_password`.

### 2. Uruchomienie

```bash
cd terraform
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Weryfikację zasobów można wykonać bezpośrednio po zakończeniu `apply`:

```bash
terraform output
curl -I http://<adres-DNS-Application-Load-Balancer>
```

Projekt nie definiuje obecnie żadnych `output`, więc adresy ALB i NLB należy odczytać z konsoli EC2/AWS albo zdefiniować własne `output` w Terraform.

## Dostęp administracyjny

Serwery bastion znajdują się w podsieciach prywatnych i są przydzielane do publicznego Network Load Balancer na porcie TCP `22`. Po utworzeniu klucza `vockey` można połączyć się przez adres DNS NLB:

```bash
ssh -i labsuser.pem ec2-user@<adres-DNS-Network-Load-Balancer>
```

Bezpośredni SSH do instancji WordPress jest ograniczony do ruchu pochodzącego z grupy bezpieczeństwa bastionów.

## Struktura projektu

```text
terraform/
├── providers.tf       # Konfiguracja providerów AWS i Terraform
├── variables.tf       # Zmienne oraz konfiguracja środowisk
├── terraform.tfvars   # Konkretne wartości wdrożenia
├── vpc.tf             # VPC, podsieci, NAT, routing i EIP
├── security.tf        # Grupy zabezpieczeń
├── data.tf            # Aurora i EFS
├── compute.tf         # ALB, ASG, bastiony i NLB
└── mount_efs.sh       # Instalacja WordPress i montowanie EFS
```

## Konfiguracja WordPress

Skrypt `mount_efs.sh` wykonywany podczas tworzenia instancji:

1. aktualizuje Amazon Linux,
2. instaluje Apache, PHP i `amazon-efs-utils`,
3. montuje EFS w `/var/www/html`,
4. pobiera i rozpakowuje WordPress, jeśli katalog EFS jest pusty,
5. nadaje uprawnienia użytkownikowi `apache`,
6. uruchamia i włącza usługę `httpd`.

Po uruchomieniu infrastruktury należy uzupełnić konfigurację WordPressa z danymi endpointu Aurora, nazwą bazy `wordpress`, użytkownikiem `admin` oraz hasłem podanym w Terraform.

## Usuwanie infrastruktury

```bash
cd terraform
terraform destroy
```

Usunięcie zasobów może trwać, ponieważ Terraform usuwa kolejno zależne zasoby sieciowe, bazodanowe i obliczeniowe.

## Znane ograniczenia

- `local.current_env` używane w `compute.tf` nie jest zdefiniowane; konfiguracja środowisk definiuje `local.cfg`. Przed wdrożeniem należy ujednolicić nazewnictwo i użyć `local.cfg`.
- Wartości domyślne oraz parametr `terraform.tfvars` muszą wskazywać ten sam region i istniejące ID AMI.
- Klucz `vockey` oraz brakujące dane AMI są zależne od konkretnego laboratorium AWS.
- Brak HTTPS na Application Load Balancerze i ograniczenia SSH zależne od źródła ruchu pozostają do uzupełnienia na środowisku produkcyjnym.
