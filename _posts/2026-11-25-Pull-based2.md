---
title: "Building a Pull-Based GitOps Pipeline: Hub and Spoke + Monitoring Tools "
date: 2026-11-25
tags: [Clouds,linux, devops,system,infrastructure,Terraform,terraform,Argocd,k8s,kubernetes,Jenkins,Cloud,Infra]
header:
  teaser: /assets/images/pullbased-hub&spoke-observ/1.jpg
categories: [DevOps, Clouds,linux,Linux,Server,iac,infrastructure]
---
![asdjbasd](/assets/images/pullbased-hub&spoke-observ/1.jpg)

### Overview

Oke melanjutkan series pull based kali ini saya akan memutuskan bahwa saya akan menggunakan infrastructure dari hub and spoke tetap menggunakan dua cluster jakarta (Hub) dan bandung (spoke),namun saya akan menambahkan satu hal baru yaitu observ stack seperti biasa saya menggunakan plg stack,tapi 
ada satu hal saya hanya akan menggunakan satu plg stack untuk memonitoring dua cluster,nah sama seperti di hub and spoke satu argocd mengatur pull untuk dua cluster plg stack juga akan saya buat sama seperti itu,tanpa berlama-lama lagi ayo masuk ke pembahasaanya


| Node        | CPU     | RAM  | Storage | Network                                             |
|-------------|---------|------|---------|---------------------------------------------------- |
| **Master-cluster-Jakarta**  | 2 cores | 2GB  | 20GB    | 1 Adapters   ( Static Ip )          |
| **Worker 1-cluster-Jakarta**| 2 cores | 3.5GB  | 30GB    | 1 Adapters   ( Static Ip )          |
| **Worker 2-cluster-Jakarta**| 2 cores | 3.5GB  | 30GB    | 1 Adapters   ( Static Ip )          |
| **Master-cluster-Bandung**  | 2 cores | 2GB  | 10GB    | 1 Adapters   ( Static Ip )          |
| **Worker 1-cluster-Bandung**| 2 cores | 2GB  | 10GB    | 1 Adapters   ( Static Ip )          |
| **Worker 2-Cluster-Bandung**| 2 cores | 2GB  | 10GB    | 1 Adapters   ( Static Ip )          |
| **Jenkins**                 | 7 cores | 7GB  | 240GB   |                Wlan                 |

![asdainf](/assets/images/pullbased-hub&spoke-observ/12.png)

### Structure Folder

Untuk structure folder akan terdiri dari dua folder yang pertama untuk terraform 

```
terraform-setup/
├── .terraform/
├── compute.tf
├── main.tf
├── prep-vm.tf
├── prep-2.tf
├── compute-cluster-2.tf
```

yang kedua yaitu ansible

```
k8s/
├── ansible.cfg
├── inventory
├── playbook-allow-port-native.yaml
├── playbook-ip-native.yaml
├── playbook-join-native.yaml
├── playbook-kubernetes-native.yaml
├── playbook-pkg-native.yaml
├── playbook-swap-native.yaml
├── playbook-config-native.yaml
├── argocd-native.yaml
├── service-account.yaml
├── clusterrole.yaml
├── role-binding.yaml
├── observ-native.yaml
├── obser_2-native.yaml
```

dan yang terakhir yaitu 

```
cluster-side/
├── alert-manager.yaml
```

### Tools

- **Wsl** : v0.2.1
- **Terraform** : v1.15.8
- **OS Laptop 1** : Windows 11 Pro
- **OS WSL2 Subsystem** : Ubuntu 24.04 LTS
- **OS Ubuntu VM (K8s Nodes)** : 24.04 LTS
- **OS Ubuntu Jenkins Node (Bare Metal)** : 25.04
- **Kubernetes** : 1.28
- **Containerd** : 2.2.4
- **Java** : 21
- **Docker** : v29.1.3
- **Ansible** : v2.16+
- **Jenkins** : 2.56
- **KVM** : 8.2.2
- **QEMU** : 8.2.2
- **Libvirt** : 10.0.0
- **Network** : Flannel
- **ArgoCD** : v3.5.x
- **GitLab** : SaaS
- **Ngrok** 
- **Alertmanager** : v0.34.0
- **Loki** : 3.6.7
- **Loki Canary** : 3.6.7
- **Loki Gateway (nginx)** : 1.29-alpine
- **Grafana** : 13.1.0
- **Prometheus Operator** : v0.92.1
- **Prometheus Config Reloader** : v0.92.1
- **Kube State Metrics** : v2.19.1
- **Prometheus** : v3.13.1
- **Node Exporter** : v1.12.0
- **Promtail** : 3.5.1

  
### Reasoning 
Untuk alasana kenapa saya memilih meneruskan series pull based menggunakan hub and spoke infrastructure karena infra ini tersentralisasi dan 
mudah untuk memanage cluster hanya dari satu dashboard argocd,dan alasan kedua kenapa saya memilih hanya menggunakan satu stack plg di cluster 
jakarta saja karena dengan alasan yang sama kemudahan untuk memanage cluster dan tentu tersentralisasi dengan baik, alasan ketiga saya tidak
akan membuat plg stack sebagai application dan didalam sebuah namespace didalam argocd karena saya ingin mendeploy plg stack sebagai stand alone 
karena saya tetap mengikuti cara lama deploy observ tools sebagai stand alone dan juga sudah ada manifest baru sih jadinya saya mau coba hehe
,tapi ingat ada trade off,dengan menggunakan infra seperti ini resiko keamanan akan meningkat karena jika cluster hub down semua infra lumpuh,dan ada sedikit perubahan pada spesifikasi dari cluster untuk worker di cluster jakarta saya tingkatkan memory atau ram menjadi 3,5 gb dan disk jadi 30 gb,karena kedua node tadi berperan menjalankan workload yang cukup tinggi,di project project sebelumnya memang hanya 2 gb memory dan 10 gb disk jadinya saya sering menunggu lama untuk semua pods berjalan,dan itu terjadi sebelum adanya argocd setelah ada argocd beban bertambah jadinya 
saya hanya mendapatkan oom dari pods :(

### prerequisites
Sebelum masuk ke setup project saya harap beberapa kondisi dibawah ini terpenuhi
- **K8S**      : Kubernetes sudah harus terinstall di kedua cluster
- **LAPTOP 2** : Laptop sudah harus terinstall jenkins (Berperan sebagai Ci) dan Terrform
- **WSL**      : Di wsll yang berjalan di laptop 1 sudah terinstall KVM/QEMU
- **CLUSTER**  : 2 (Jakarta dan Bandung)
- **NODE**     : 6 Node (masing-masing 3 node untuk setiap cluster)
- **ARGOCD**   : Argocd sudah terinstall di cluster jakarta
- **ARGOCD**   : Jakarta sudah menjadi hub dan Bandung sudah menjadi spoke
oke untuk bagian setup k8s,terraform,java bisa baca project awal kvm [disini](https://rizkiyusupk.github.io/devops/kubernetes/linux/server/iac/infrastructure/kvm/) lalu untuk setup cluster jadi 2 baca bagian manifest bandung scale cluster [disini](https://rizkiyusupk.github.io/case-studies/scale-nodes/),dan untuk bagian installasi argocd baca [disini](https://rizkiyusupk.github.io/devops/clouds/linux/server/iac/infrastructure/pull-based1/) lalu untuk bagian mengubah jakarta menjadi hub dan bandung menjadi spoke ada [disini](https://rizkiyusupk.github.io/case-studies/Hub_and_spoke/),oke jadi dasarnya sudah ada semua 

### Catatan Kompatibilitas
Dites pada: VM Ubuntu 22.04 (jammy, dari image cloud) dan node Jenkins Ubuntu 25.04.
Kalau memakai rilis Ubuntu lain, alur playbook dan module-nya sama. Yang perlu
disesuaikan hanya yang bergantung pada codename rilis:
- HashiCorp: ubah `hashicorp_suite` bila suite rilis belum ada di repo mereka.
- Docker: pastikan `download.docker.com` sudah punya suite untuk rilis tersebut.
- Terraform: ganti URL image di `prep-vm.tf`.


### Setup
