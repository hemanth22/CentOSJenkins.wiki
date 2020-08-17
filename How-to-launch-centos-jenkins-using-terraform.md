__Pre-requisite__  

- Install latest version of terraform - v0.13.0
- docker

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
    external = 8080
    internal = 8080
    protocol = "tcp"
  }
}

output "docker_port" {
  value = docker_container.jenkinsx.ports[0].external
}

output "ip_address" {
  value = docker_container.jenkinsx.ports[0].ip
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
Command to execute the terraform code, this command will download the docker image, if it not available in the local system.  
```
terraform apply --auto-approve
```