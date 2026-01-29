# Implement Load Balancing On Compute Engine  
  
## Overview:  
Create an auto-mode VPC network with firewall rules and three VM instances.  
Configure load balancing to explore the connectivity for the VM instances.  
  
## Task:  
 1. Create multiple web server instances with firewall rules.  
 2. Configure a load balancing service.  
 3. Create an HTTP load balancer.  
  
### Configuration Settings:  
VM Instance 1: web1  
VM Instance 2: web2  
VM Instance 3: web3  
Region:   
Zone:   
Series: E2  
Machine Type: e2-small  
Tags: network-lb-tag  
image-family: debian-12  
image-project: debian-cloud  
  
Static External IP: network-lb-ip-1  
Target-Pool: www-pool  
Ports: 80  
  
Backend Template: lb-backend-template  
Tags: allow-health-check  
Managed Instance Group: lb-backend-group  
machine-type: e2-medium  
image-family and image-project: same as previously created VMs: fw-allow-health-check, fw-allow-health-check  
Allow Source-Ranges: 130.211.0.0/22, 35.191.0.0/16  
Traffic: ingress  
Port: 80  
External IP Address: lb-ipv4-1  
Health Check: http-basic-check  
URL Map: web-map-http  
Target Http Proxy: http-lb-proxy  
    
### Set Project, Zone, Region.  
ZONE=$(gcloud compute project-info describe \  
  --format="value(commonInstanceMetadata.items[google-compute-default-zone])")  
  
REGION="${ZONE%-*}"  
  
PROJECT_ID=$(gcloud config get-value project)  
  
## TASK 1: CREATE WEB SERVERS.  
for i in 1 2 3; do  
    gcloud compute instances create web$i \  
        --zone=$ZONE \  
        --machine-type=e2-small \  
        --tags=network-lb-tag \  
        --network=default \  
        --image-family=debian-12 \  
        --image-project=debian-cloud \  
        --metadata=startup-script="#!/bin/bash   
            apt-get update   
            apt-get install apache2 -y   
            service apache2 restart   
done  
  
### Firewall for Network LB.  
gcloud compute firewall-rules create www-firewall-network-lb \  
    --allow tcp:80 \  
    --network=default \  
    --target-tags=network-lb-tag  
  
## TASK 2: NETWORK LOAD BALANCER.  
gcloud compute addresses create network-lb-ip-1 \  
--region=$REGION  
  
gcloud compute http-health-checks create basic-check  
  
gcloud compute target-pools create www-pool \  
--region=$REGION -\  
-http-health-check basic-check  
  
gcloud compute target-pools add-instances www-pool \  
--instances=web1,web2,web3 \  
--zone=$ZONE  
  
gcloud compute forwarding-rules create www-rule \  
--region=$REGION \  
--ports=80 \  
--address=network-lb-ip-1 \  
--target-pool=www-pool  
  
NLB_IP=$(gcloud compute forwarding-rules describe www-rule \  
--region=$REGION \  
--format="get(IPAddress)")  
  
## TASK 3: HTTP LOAD BALANCER.  
### Create Instance Template.  
gcloud compute instance-templates create lb-backend-template \  
  --machine-type=e2-medium \  
  --tags=allow-health-check \  
  --image-family=debian-12 \  
  --image-project=debian-cloud \  
  --metadata=startup-script="#!/bin/bash  
       apt-get update  
       apt-get install apache2 -y  
       vm=\$(hostname)  
       echo \"Page served from: \$vm\" > /var/www/html/index.html  
       systemctl restart apache2"  
  
### Managed Instance Group  
gcloud compute instance-groups managed create lb-backend-group \  
  --template=lb-backend-template \  
  --size=2 \  
  --zone=$ZONE  
  
### Firewall for Health Check.  
gcloud compute firewall-rules create fw-allow-health-check \  
  --network=default \  
  --action=allow \  
  --direction=ingress \  
  --source-ranges=130.211.0.0/22,35.191.0.0/16 \  
  --target-tags=allow-health-check \  
  --rules=tcp:80  
  
### Global IP.  
gcloud compute addresses create lb-ipv4-1 \  
  --ip-version=IPV4 \  
  --global  
  
LB_IP=$(gcloud compute addresses describe lb-ipv4-1 \  
  --global --format="get(address)")  
  
### Health check.  
gcloud compute health-checks create http http-basic-check --port=80  
  
### Backend service.  
gcloud compute backend-services create web-backend-service \  
  --protocol=HTTP \  
  --port-name=http \  
  --health-checks=http-basic-check \  
  --global  
  
gcloud compute backend-services add-backend web-backend-service \  
  --instance-group=lb-backend-group \  
  --instance-group-zone=$ZONE \  
  --global  
  
### URL Map & Proxy.  
gcloud compute url-maps create web-map-http \  
  --default-service web-backend-service  
  
gcloud compute target-http-proxies create http-lb-proxy \  
  --url-map=web-map-http  
  
### Forwarding rule.  
gcloud compute forwarding-rules create http-content-rule \  
  --address=lb-ipv4-1 \  
  --global \  
  --target-http-proxy=http-lb-proxy \  
  --ports=80