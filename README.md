<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Virtual Private Cloud

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-vpc)

**Author:** PATRICK ADDAI  
**Email:** patrickaddai1689@gmail.com

---

## Build a Virtual Private Cloud (VPC)

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-vpc_2facf927)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon Virtual Private Cloud (VPC) is a virtual network dedicated to your AWS account, offering a logically isolated section of the AWS Cloud where you can launch AWS resources. It allows you to have complete control over your virtual network, including IP address ranges, subnets, and routing tables. VPCs are useful for enhancing security, isolating resources, and managing network traffic within the AWS environment

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create an isolated network environment within AWS. This allowed me to launch and manage resources with complete control over networking, including IP address ranges, subnets, and route tables. I leveraged this control to establish a secure and private network for my application's resources. 

### One thing I didn't expect in this project was...

One thing I didn't expect is on how to use AWS CLI to create VPC, Subnet and Internet Gateway. 

### This project took me...

The project took me about 1.5 hour including demo time.

---

## Virtual Private Clouds (VPCs)

VPC are logically isolated section of a public cloud network, allowing organizations to create and manage their own private network within the public cloud. 

When you created your AWS account, AWS automatically sets up a default VPC for you! This default VPC is why you could launch resources (e.g. EC2 instances) and connect services together from Day 1 of using AWS. 

To set up my VPC, I had to define an IPv4 CIDR block, which is a range of IPv4 addresses represented using CIDR notation, which is a way to indicate both the network portion and the host portion of an IP address.
For example, 10.0.0.0/16 means the first 16 bits of your IP address (10.0) are fixed, but the remaining 16 bits (i.e. the second half of the IP address) can be allocated however you like. Addresses within this CIDR block start at 10.0.0.0 and go up to 10.0.255.255.

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-vpc_2facf927)

---

## Subnets

Subnets are like different neighborhoods inside your city. You use subnets to group resources with similar access rules and restrictions. Some subnets might be public areas that all resources can access (public subnets) while others are private areas with limited access (private subnets).

There are already subnets existing in my account, one for every availabilty zone in the Region. The default VPC in my account comes with predefined subnets in each Availability Zone of a Region, which means you'll see 3 subnets on your page if your Region has 3 Availability Zones.

Once I created my subnet, I enabled auto-assign public IPv4 address for a subnet. This setting makes sure any EC2 instance launched in that subnet will instantly get a public IP address so you won't have to create one manually.

The difference between public and private subnets are A public subnet is connected to the internet .Resources inside a public subnet can communicate with external networks.

A private subnet does not have direct internet access. You'd use it for internal resources that don’t need to be publicly accessible.

 For a subnet to be considered public, it has to connect to an internet gateway to call it public.

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-vpc_157c4219)

---

## Internet gateways

Internet gateways are key VPC component to making applications available on the internet. By attaching an internet gateway, your instances can access the internet and be accessible to external users

Attaching an internet gateway to a VPC means resources in your VPC can now access the internet. The EC2 instances with public IP addresses also become accessible to users, so your applications hosted on those servers become public too.

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-vpc_4ae90410)

---

## Using the AWS CLI

VPC resources could also be created with CloudShell, which is a shell in your AWS Management Console, which means it's a space for you to run code. The awesome thing about AWS CloudShell is that it already has AWS CLI pre-installed. CLI is a software that lets you create, delete and update AWS resources with commands instead of clicking through your console.

You usually have to install AWS CLI into your computer to use it, but in our case, CloudShell already has CLI installed for us (everybody say thank you CloudShell ).

To set up a VPC or a subnet, you can use the command aws ec2 create-subnet --vpc-id [VPC-ID]. Make sure to avoid errors by including CIDR block to your create-subnet command.

Compared to using the AWS Console, an advantage of using commands is everything is done so quick and fast. An advantage of using the Console is the steps can de seen at all times when you open the console. Overall, I preferred AWS Console to AWS CLI

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-vpc_9b2465411)

---

---
