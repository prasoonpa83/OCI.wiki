# Calculating IP and Subnets Manually

## Step 1: Understand CIDR Notation

Eg: 192.168.10.25/27

IP Address = 192.168.10.25
CIDR =/27

Subnet Mask for /27 is 11111111.11111111.11111111.11100000

Cover to decimal: 255.255.255.224

## Step 2: Finding Block Size

Block Size = 256 - 224 (Last octet of subnet mask) = 32

Subnet ranges are: 0 32 64 96 128 160 192 224

## Step 3: Find Network Address

Given IP : 192.168.10.25

Range containing '25' : 0-31

Network Address is 192.168.10.0

## Step 4: Find Broadcast Address

Next subnet starts at 32

So braodcast = 31

Broadcast Address is 192.168.10.31

## Step 5: Find Valid Host Range

First Host is 192.168.10.1

Last Host is 192.168.10.30


