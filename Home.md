Welcome to the linked-arm-template wiki!

This repository contains Azure Resource Manager (ARM) templates. The template is designed to have necessary resources that are needed to create a cluster file server infrastructure (guest cluster) inside the Azure subscription such as Two-Node, Three-node etc. The main template called azuredeploy.json contains linked templates that will create VMs within an availability set, a basic internal load balancer.

Another linked template to install a DSC extension to the VMs that joins the VMs to the Domain that is already present, installs file server role and failover cluster roles and reboots the VMs is in progress.