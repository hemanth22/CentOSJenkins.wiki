

__Copy paste below terraform code in the filename: `main.tf`__  

```
terraform {
  required_providers {
    docker = {
      source = "terraform-providers/docker"
    }
  }
}

provider "docker" {}

resource "docker_network" "jenkinsx" {
  name = "jenkinsx"
}

resource "docker_volume" "data_jenkinsx" {}

resource "docker_container" "jenkinsx" {
  name = "jenkinsx"
  image = "bitroid/centosjenkins:release-3.2.0"
  privileged = true
  memory = "3072"
  network_mode = docker_network.jenkinsx.name

  mounts {
    target = "/var/lib/jenkins"
    source = "data_jenkinsx"
    type = "volume"
  }

  ports {
    external = 8082
    internal = 8080
    protocol = "tcp"
  }
}
```

__Commands to execute:__  

Command to download the docker plugin

```
terraform init
```

Command to check the plan

```
terraform plan
```
Command to execute the terraform code
```
terraform apply --auto-approve
```