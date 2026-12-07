---
sidebar_position: 2
keywords:
  - pdf
---

# Kamal Konfigurieren

Im Musterbeispiel verwenden wir [Kamal](https://kamal-deploy.org) um die
Applikation zu einer EC2 Virtuellen Instanz auf AWS zu deployen.

Natürlich hätte AWS viele andere Möglichkeiten eine App zu deployen. Diese sind
jedoch alle AWS spezifisch und erschweren das Portieren. Das Modul hat den
Anspruch, Techniken zu vermitteln, welche Open-Source sind und es Euch
ermöglicht das Wissen ohne teure Lizenzen auch privat oder im Geschäft
anzuwenden.

## Was ist Kamal?

> [Kamal](https://kamal-deploy.org) offers zero-downtime deploys, rolling
> restarts, asset bridging, remote builds, accessory service management, and
> everything else you need to deploy and manage your web app in production with
> Docker. Originally built for Rails apps, Kamal will work with any type of web
> app that can be containerized.

<details>
  <summary>Video zu Kamal vom Erfinder</summary>
  <YouTube id="QC4b2teG_hc" />
</details>

## Neuer Branch erstellen

Wie immer, wenn man ein neues Feature entwickelt sollte dies in einem neuen
Branch geschehen.

`git checkout -b feat/kamal`

## Kamal Dateien kopieren

Auch für Kamal existieren bereits die Dateien der
[Musterlösung](https://github.com/herrhodel/modul-324-muster/tree/main/kamal),
wie davor von Terraform.

- Kopiert nun den gesamten Ordner
  [`kamal`](https://github.com/herrhodel/modul-324-muster/tree/main/kamal)

:::caution

- Achtet darauf, dass im
  [**app/Dockerfile**](https://github.com/herrhodel/modul-324-muster/blob/main/app/Dockerfile#L6-L6),
  nach dem letzten `FROM` ein `LABEL service="myapp"` existieren muss.
- Das Label entspricht dem
  [**`service` Name der Kamal Konfiguration**](https://github.com/herrhodel/modul-324-muster/blob/main/kamal/config/deploy.yml#L5-L5).

```dockerfile title="app/Dockerfile"
...
# INFO: Das label "service" muss gesetzt damit kamal deploy funktioniert
#       Der Wert muss gleich sein wie der name `../kamal/config/deploy.yml`
LABEL service="myapp"
...
```

```yaml title="kamal/config/deploy.yml"

...
# WARNING: muss gleich sein zum Label "service" des zu deployende Dockerfile
#          siehe: `../../app/Dockerfile`
service: myapp
...
```

:::

## GitHub Action starten

Nun könnt Ihr die Action "Setup Infrastructure on Amazon AWS" erneut starten.
Dieses Mal sollte auch der Job "Bootstrap Kamal on AWS EC2 instance"
funktionieren, da nun die Kamal Konfiguration existiert.

:::info

Wer das Video geschaut hat, sieht das DHH die Befehle direkt lokal, im Terminal,
ausführt. Dies wäre auch möglich, wenn Ihr die Credentials auf euren Rechner
kopiert und lokal auch Kamal installiert. Wir führen die Befehle direkt in einer
GitHub Action aus, sodass es garantiert überall funktioniert.

- https://github.com/herrhodel/modul-324-muster/blob/main/.github/workflows/aws-infrastructure.yml#L80-L96

:::

## Kamal für mehrere Container

Jedes Dockerfile, das als Image mit Kamal deployet werden soll benötigt ein
eigenes Kamal `deploy.yml`. Wenn nun mehrere Images Deployen werden sollen, kann
man dies auf zwei Arten bewerkstelligen.

Bei beiden Arten muss jedoch `kamal deploy` für das jeweilige Image separat
ausgeführt werden.

### Jede App hat einen eigenen Kamal Ordner

- /backend/kamal/config/deploy.yml
- /frontend/kamal/config/deploy.yml

Bei dieser Version muss in der Action `kamal deploy` im jeweiligen Ordner
ausgeführt werden.

### Der globale Kamal Ordner hat zwei deploy.yml

- /kamal/config/deploy-frontend.yml
- /kamal/config/deploy-backend.yml

Bei dieser Version muss in der Action dem Befehl `kamal deploy` den Parameter
`--config-file` mitgegeben werden.

```bash
kamal deploy --config-file config/deploy-frontend.yml
kamal deploy --config-file config/deploy-backend.yml
```

### Konfiguration

#### Service Name

Der name vom Service (Container) wird unter dem Key `service: service-name`
definiert. Diese muss mit dem `LABEL service=service-name` übereinstimmen.
Natürlich müssen die zwei Services einen eigenen Namen besitzen.

```yaml title="kamal/config/deploy-frontend.yml"
service: frontend
```

```yaml title="kamal/config/deploy-backend.yml"
service: backend
```

```Dockerfile title="frontend/Dockerfile"
LABEL service=frontend
```

```Dockerfile title="backend/Dockerfile"
LABEL service=backend
```

#### Image name und Elastic Container Registry

Der Image-Name bezieht sich auf die Elastic Container Registry in AWS. Siehe
`name = "m324/service-name"` im `terraform/main.tf`.

```yaml title="kamal/config/deploy-frontend.yml"
image: m324/frontend
```

```terraform title="terraform/main.tf"
# INFO : https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_repository
resource "aws_ecr_repository" "myecr_frontend" {
  name                 = "m324/frontend"
  image_tag_mutability = "MUTABLE"
  force_delete         = true
  encryption_configuration {
    encryption_type = "KMS"
  }
  image_scanning_configuration {
    scan_on_push = true
  }
  tags = {
    App = "myapp"
  }
}
```

Wenn also ein weiteres Image nach AWS deployet werden will, muss im
`terraform/main.tf` eine weitere Elastic Container Registry erstellt werden.

```yaml title="kamal/config/deploy-backend.yml"
image: m324/backend
```

```terraform title="terraform/main.tf"
# INFO : https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_repository
resource "aws_ecr_repository" "myecr_backend" {
  name                 = "m324/backend"
  image_tag_mutability = "MUTABLE"
  force_delete         = true
  encryption_configuration {
    encryption_type = "KMS"
  }
  image_scanning_configuration {
    scan_on_push = true
  }
  tags = {
    App = "myapp"
  }
}
```

#### Routing

Die beiden Images werden auf denselben Server deployet. Damit diese einzel
geroutet werden können, muss das "Path based routing" angepasst werden. So wird
z.B. unter `/api` das Backend abgesprochen und unter `/` das Frontend.

- https://kamal-deploy.org/docs/configuration/proxy/#path-based-routing

```yaml title="kamal/config/deploy-backend.yml"
proxy:
  host: <%= ENV.fetch('KAMAL_SERVER_IP') %>
  app_port: 80
  path_prefix: /api
  healthcheck:
    path: /up
    interval: 2
    timeout: 2
# Seten von Environm
```

```yaml title="kamal/config/deploy-frontend.yml"
proxy:
  host: <%= ENV.fetch('KAMAL_SERVER_IP') %>
  app_port: 80
  // highlight-start
  path_prefix: /
  // highlight-start
  healthcheck:
    path: /up
    interval: 2
    timeout: 2
# Seten von Environm
```
