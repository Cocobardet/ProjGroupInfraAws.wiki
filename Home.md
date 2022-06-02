# Initialiser AWS

1. Installer le client AWS en cliquant [ici](https://aws.amazon.com/fr/cli/)

2. Configurer AWS en ligne de commande

```csharp
[Query]

aws configure

[Result]

AWS Access Key ID [None]:
AWS Secret Access Key [None]:
Default region name [None]:
Default output format [None]:
```

# Créer un VPC en ligne de commandes

Pour créer un VPC il faut d'abord avoir initialisé AWS

1. Créer un VPC 

```csharp
[Query]

aws ec2 create-vpc --cidr-block 108.0.0.0/24

[Result]

{
    "Vpcs": [
        {
            "CidrBlock": "108.0.0.0/24",
            "DhcpOptionsId": "dopt-098d6841ddf6d32fe",
            "State": "available",
            "VpcId": "vpc-02976f7088fc00e68",
            "OwnerId": "709024702237",
            "InstanceTenancy": "default",
            "CidrBlockAssociationSet": [
                {
                    "AssociationId": "vpc-cidr-assoc-02045f79b8dbbbaa7",
                    "CidrBlock": "108.0.0.0/24",
                    "CidrBlockState": {
                        "State": "associated"
                    }
                }
            ],
            "IsDefault": false
        }
    ]
}
```

2. Vérifier que votre VPC a été créé

```csharp
[Query]

aws ec2 describe-vpcs

[Result]

{
    "Vpcs": [
        {
            "CidrBlock": "108.0.0.0/24",
            "DhcpOptionsId": "dopt-098d6841ddf6d32fe",
            "State": "available",
            "VpcId": "vpc-02976f7088fc00e68",
            "OwnerId": "709024702237",
            "InstanceTenancy": "default",
            "CidrBlockAssociationSet": [
                {
                    "AssociationId": "vpc-cidr-assoc-02045f79b8dbbbaa7",
                    "CidrBlock": "108.0.0.0/24",
                    "CidrBlockState": {
                        "State": "associated"
                    }
                }
            ],
            "IsDefault": false
        }
    ]
}
```


# Créer un VPC via Internet

1. Se connecter à son compte AWS en cliquant [ici](https://aws.amazon.com/fr/?nc2=h_lg)

2. Rechercher "VPC" et cliquer sur "Vos VPC"

![image1](./Images/ResearchVPC.png)

3. Entrer une plage d'adresses IPV4 avec son masque de sous-réseau et cliquer sur "créer un VPC"

![image2](./Images/CreateVPC.png)

# Créer deux subnets en ligne de commandes
1. Créer un subnet

```csharp
[Query]

aws ec2 create-subnet --vpc-id vpc-02976f7088fc00e68 --cidr-block 108.0.0.0/25

[Result]

{
    "Subnet": {
        "AvailabilityZone": "us-east-2b",
        "AvailabilityZoneId": "use2-az2",
        "AvailableIpAddressCount": 123,
        "CidrBlock": "108.0.0.0/25",
        "DefaultForAz": false,
        "MapPublicIpOnLaunch": false,
        "State": "available",
        "SubnetId": "subnet-07c3fa54dccc8aebc",
        "VpcId": "vpc-02976f7088fc00e68",
        "OwnerId": "709024702237",
        "AssignIpv6AddressOnCreation": false,
        "Ipv6CidrBlockAssociationSet": [],
        "SubnetArn": "arn:aws:ec2:us-east-2:709024702237:subnet/subnet-07c3fa54dccc8aebc",
        "EnableDns64": false,
        "Ipv6Native": false,
        "PrivateDnsNameOptionsOnLaunch": {
            "HostnameType": "ip-name",
            "EnableResourceNameDnsARecord": false,
            "EnableResourceNameDnsAAAARecord": false
        }
    }
}
```
2. Créer un deuxième subnet en ajoutant 128 au dernier octet de la plage IP

```csharp
[Query]

aws ec2 create-subnet --vpc-id vpc-02976f7088fc00e68 --cidr-block 108.0.0.128/25

[Result]

{
    "Subnet": {
        "AvailabilityZone": "us-east-2b",
        "AvailabilityZoneId": "use2-az2",
        "AvailableIpAddressCount": 123,
        "CidrBlock": "108.0.0.128/25",
        "DefaultForAz": false,
        "MapPublicIpOnLaunch": false,
        "State": "available",
        "SubnetId": "subnet-04f363767403c6252",
        "VpcId": "vpc-02976f7088fc00e68",
        "OwnerId": "709024702237",
        "AssignIpv6AddressOnCreation": false,
        "Ipv6CidrBlockAssociationSet": [],
        "SubnetArn": "arn:aws:ec2:us-east-2:709024702237:subnet/subnet-04f363767403c6252",
        "EnableDns64": false,
        "Ipv6Native": false,
        "PrivateDnsNameOptionsOnLaunch": {
            "HostnameType": "ip-name",
            "EnableResourceNameDnsARecord": false,
            "EnableResourceNameDnsAAAARecord": false
        }
    }
}
```
3. Contrôler que les subnets ont bien été créés

```csharp
[Query]

aws ec2 describe-subnets

[Result]

{
            "AvailabilityZone": "us-east-2b",
            "AvailabilityZoneId": "use2-az2",
            "AvailableIpAddressCount": 123,
            "CidrBlock": "108.0.0.0/25",
            "DefaultForAz": false,
            "MapPublicIpOnLaunch": false,
            "MapCustomerOwnedIpOnLaunch": false,
            "State": "available",
            "SubnetId": "subnet-07c3fa54dccc8aebc",
            "VpcId": "vpc-02976f7088fc00e68",
            "OwnerId": "709024702237",
            "AssignIpv6AddressOnCreation": false,
            "Ipv6CidrBlockAssociationSet": [],
            "SubnetArn": "arn:aws:ec2:us-east-2:709024702237:subnet/subnet-07c3fa54dccc8aebc",
            "EnableDns64": false,
            "Ipv6Native": false,
            "PrivateDnsNameOptionsOnLaunch": {
                "HostnameType": "ip-name",
                "EnableResourceNameDnsARecord": false,
                "EnableResourceNameDnsAAAARecord": false
            }
        },
        {
            "AvailabilityZone": "us-east-2b",
            "AvailabilityZoneId": "use2-az2",
            "AvailableIpAddressCount": 123,
            "CidrBlock": "108.0.0.128/25",
            "DefaultForAz": false,
            "MapPublicIpOnLaunch": false,
            "MapCustomerOwnedIpOnLaunch": false,
            "State": "available",
            "SubnetId": "subnet-04f363767403c6252",
            "VpcId": "vpc-02976f7088fc00e68",
            "OwnerId": "709024702237",
            "AssignIpv6AddressOnCreation": false,
            "Ipv6CidrBlockAssociationSet": [],
            "SubnetArn": "arn:aws:ec2:us-east-2:709024702237:subnet/subnet-04f363767403c6252",
            "EnableDns64": false,
            "Ipv6Native": false,
            "PrivateDnsNameOptionsOnLaunch": {
                "HostnameType": "ip-name",
                "EnableResourceNameDnsARecord": false,
                "EnableResourceNameDnsAAAARecord": false
            }
        }
```