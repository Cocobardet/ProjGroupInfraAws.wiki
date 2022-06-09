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
# Créer et attacher une internet gateway au VPC
1. Créer une internet gateway

```csharp
[Query]

aws ec2 create-internet-gateway

[Result]

{
    "InternetGateway": {
        "Attachments": [],
        "InternetGatewayId": "igw-0aad8dff8d31a5281",
        "OwnerId": "709024702237",
        "Tags": []
    }
}
```
2. Attacher l'internet gateway au VPC
```csharp
[Query]

aws ec2 attach-internet-gateway --internet-gateway-id igw-0aad8dff8d31a5281 --vpc-id vpc-02976f7088fc00e68

[Result]

{

}
```
3. Vérifier que votre internet gateway est bien attachée au VPC

```csharp
[Query]

aws ec2 describe-internet-gateways

[Result]

{
    "InternetGateways": [
        {
            "Attachments": [
                {
                    "State": "available",
                    "VpcId": "vpc-02976f7088fc00e68"
                }
            ],
            "InternetGatewayId": "igw-0aad8dff8d31a5281",
            "OwnerId": "709024702237",
            "Tags": []
        }
    ]
}
```

# Créer une route table

1.Créer une route table

```csharp
[Query]

aws ec2 create-route-table --vpc-id vpc-02976f7088fc00e68

[Result]

{
    "RouteTable": {
        "Associations": [],
        "PropagatingVgws": [],
        "RouteTableId": "rtb-035bce258250b4fc3",
        "Routes": [
            {
                "DestinationCidrBlock": "108.0.0.0/24",
                "GatewayId": "local",
                "Origin": "CreateRouteTable",
                "State": "active"
            }
        ],
        "Tags": [],
        "VpcId": "vpc-02976f7088fc00e68",
        "OwnerId": "709024702237"
    }
}
```
# Création et gestion d'un groupe de sécurité

1. Créer un groupe de sécurité

```csharp
[Query]

aws ec2 create-security-group --group-name NATSG --description "My security group" --vpc-id vpc-02976f7088fc00e68

[Result]

{
    "GroupId": "sg-00f01cd12f2797045"
}
```

2. Créer des règles de connexions entrantes

2.1 En SSH (cidr IP du CPNV)

```csharp
[Query]

aws ec2 authorize-security-group-ingress --group-id sg-00f01cd12f2797045 --protocol tcp --port 22 --cidr 193.5.240.9/32

[Result]

{
    "Return": true,
    "SecurityGroupRules": [
        {
            "SecurityGroupRuleId": "sgr-021e930a1487d6b72",
            "GroupId": "sg-00f01cd12f2797045",
            "GroupOwnerId": "709024702237",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 22,
            "ToPort": 22,
            "CidrIpv4": "193.5.240.9/32"
        }
    ]
}
```
2.2 En HTTP

```csharp
[Query]

aws ec2 authorize-security-group-ingress --group-id sg-00f01cd12f2797045 --protocol tcp --port 80 --cidr 108.0.0.0/24

[Result]

{
    "Return": true,
    "SecurityGroupRules": [
        {
            "SecurityGroupRuleId": "sgr-050993e9bf5c99dc2",
            "GroupId": "sg-00f01cd12f2797045",
            "GroupOwnerId": "709024702237",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 80,
            "ToPort": 80,
            "CidrIpv4": "108.0.0.0/24"
        }
    ]
}
```

2.3 En HTTPS

```csharp
[Query]

aws ec2 authorize-security-group-ingress --group-id sg-00f01cd12f2797045 --protocol tcp --port 443 --cidr 108.0.0.0/24

[Result]

{
    "Return": true,
    "SecurityGroupRules": [
        {
            "SecurityGroupRuleId": "sgr-0d0f0a1669094b55c",
            "GroupId": "sg-00f01cd12f2797045",
            "GroupOwnerId": "709024702237",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 443,
            "ToPort": 443,
            "CidrIpv4": "108.0.0.0/24"
        }
    ]
}
```
# Créer une instance

1. Créer une clé

```csharp
[Query]

aws ec2 create-key-pair --key-name NAT2.0

[Result]

{
    "KeyFingerprint": "e9:b9:71:e5:72:47:08:5e:ba:75:8b:7e:08:5f:44:5d:8f:64:25:f4",
    "KeyMaterial": "-----BEGIN RSA PRIVATE KEY-----\nMIIEpQIBAAKCAQEA3QUga1EXmj5hLqOipvZcoO6/dXTsRD5Q39zQMaX2E3h4e7iN\n14VtzK9lAzT93IchsyMrTXqFvzPlhp9ouR1Ha3A6dNZL6nL6xicW2ZzsfPc6aHA7\nykx0h2tBI/oJZxnXKTQw2442hSis6REWebEDgsRK6uLOgEgUPlv0OGwE2VSKnTHO\nYhLpYbo+SDFv7i6Urco8CYCGib0PqfQwfy8lGaFsvgFapnO34bEeglVC+t+CKn7u\na/JNrnJQ+eVCp2A5G25QeL3ZVtiJyjdSxgInSVG549CCjHR/iugVmEEbLbKt5sW9\n8aXN+xsFspsQKw4U7b0DWl96T3GC/7pT5oDeLwIDAQABAoIBAQCC7bGJwU0RE1jw\njwEglRrEPwpuIyh/OMciBiXS83R1jk0ZRXfJL4Ke2VwmbTLhe6+L9g6F5EnsvWp/\nuFkKJ/0R+Ta31ea86QYDck6H9Pzm/nG8Qpg4u9fgDLpW/JyrVdRu1TsIJRPJCBJ+\nMqA00Ja61VtoD5myxoAvfLuM3Ph2YROBC3H1r7Osexn6jg/SX74wqBOU/O2VPxcL\nRq3Wvxca4tbvZhg287SJz4dgDZEyZEo7+eNi7hJZCw4Fii1m4R725GOrCkS0bRAT\njLrH6a40iwnPHlvtbtPsguOVC3GGFigU9K1PDokVJ5Aqkq+xVkFQP5awIMs1j/Qh\nTwwjSJGBAoGBAPcf2rrFJOvoLMNyA3VScysx1W8hsy4BcVDjruHeIYx0UsQImy0D\ny42TX7bGhMfaYHY/YgAUANGF6zuxVrbykWFpYrr+1EJuyMAoMQrZFsA+XtaWxf9J\ncuOoGpGG2cekkiDle2WDecJaWb0mOX3n5HUiCkA5TkwcZIlag/7WK5DBAoGBAOT1\nQm5A8EagtaC6ayElxjxYbrWRm7PEKJw9OOV8COHs4sTIzh9b50sTKZo4ZVAqx53G\nzjPYhhsiDLehj8yJ1MxJqNCYb8eXnAUAYullVH9TvRkbcI4XK7j/EOgAPTudmN1F\n/sT/B9zxu2Y/ObILoMYmXDj8coGQvNH3pJ1OSTrvAoGAInMeWssAyqIjG1vZf5Fu\n3Kalykg4YkFxOoWC65m7s4jDwPAyMaRFzAavYRtrhzC6IcHUN46STqMMl9Ww8O//\ntESsrsS3cktfUOpJa+m3cjU/o0qBb4Udrv7QNVlHIr2eYVecTBp37tAJkoSxnwuk\nnW+RXkKe151dpognvm68xAECgYEA3eaqPKspdHo7rgwe2iB/MWtP2R/HNQIvjcV0\nSE3fWf+5hJlN1GzBDS0ETBjOcFUV5F+S6AK5bsCgbLTj5ovLNzdIquqio2HX760B\nME1qCIGDKztB6iSg1oo2u3PH5OiICCTXl9vIpiWOx7kNVPcaGhGBniVlYReDOUh3\nPZJrPPcCgYEAr6PIIndPBGh1JyJ7WeAAaQtDPFXMfk7WqYEzu1UJpBGdjOIVQ4E4\n3WG3J/jcHFo4dX6GSADQb2KgxQ4jM+s9V5UeaB0wJn1lFXqchT8P47MjpIGKTSwH\nE92D6GAU9wYOpYSVbpw7+mPKvxhAlDMAv9y8CvIpzorEwwMIf6yErxg=\n-----END RSA PRIVATE KEY-----",
    "KeyName": "NAT2.0",
    "KeyPairId": "key-0741ae9b7990649c1"
}
```

2. Créer une instance

```csharp
[Query]

aws ec2 run-instances --image-id ami-001e4628006fd3582 --count 1 --instance-type t2.micro --key-name NAT2.0 --security-group-ids sg-00f01cd12f2797045 --subnet-id subnet-07c3fa54dccc8aebc

[Result]

{
    "Groups": [],
    "Instances": [
        {
            "AmiLaunchIndex": 0,
            "ImageId": "ami-001e4628006fd3582",
            "InstanceId": "i-02361fbd133e1f2e7",
            "InstanceType": "t2.micro",
            "KeyName": "NAT2.0",
            "LaunchTime": "2022-06-09T14:22:09+00:00",
            "Monitoring": {
                "State": "disabled"
            },
            "Placement": {
                "AvailabilityZone": "us-east-2b",
                "GroupName": "",
                "Tenancy": "default"
            },
            "PrivateDnsName": "ip-108-0-0-120.us-east-2.compute.internal",
            "PrivateIpAddress": "108.0.0.120",
            "ProductCodes": [],
            "PublicDnsName": "",
            "State": {
                "Code": 0,
                "Name": "pending"
            },
            "StateTransitionReason": "",
            "SubnetId": "subnet-07c3fa54dccc8aebc",
            "VpcId": "vpc-02976f7088fc00e68",
            "Architecture": "x86_64",
            "BlockDeviceMappings": [],
            "ClientToken": "9a7e773b-bfae-45e3-9c2f-e68b324095f2",
            "EbsOptimized": false,
            "EnaSupport": true,
            "Hypervisor": "xen",
            "NetworkInterfaces": [
                {
                    "Attachment": {
                        "AttachTime": "2022-06-09T14:22:09+00:00",
                        "AttachmentId": "eni-attach-0b463d3d44ce5be8b",
                        "DeleteOnTermination": true,
                        "DeviceIndex": 0,
                        "Status": "attaching",
                        "NetworkCardIndex": 0
                    },
                    "Description": "",
                    "Groups": [
                        {
                            "GroupName": "NATSG",
                            "GroupId": "sg-00f01cd12f2797045"
                        }
                    ],
                    "Ipv6Addresses": [],
                    "MacAddress": "06:6f:93:6f:d8:74",
                    "NetworkInterfaceId": "eni-017ff5cc27adcb0f4",
                    "OwnerId": "709024702237",
                    "PrivateIpAddress": "108.0.0.120",
                    "PrivateIpAddresses": [
                        {
                            "Primary": true,
                            "PrivateIpAddress": "108.0.0.120"
                        }
                    ],
                    "SourceDestCheck": true,
                    "Status": "in-use",
                    "SubnetId": "subnet-07c3fa54dccc8aebc",
                    "VpcId": "vpc-02976f7088fc00e68",
                    "InterfaceType": "interface"
                }
            ],
            "RootDeviceName": "/dev/xvda",
            "RootDeviceType": "ebs",
            "SecurityGroups": [
                {
                    "GroupName": "NATSG",
                    "GroupId": "sg-00f01cd12f2797045"
                }
            ],
            "SourceDestCheck": true,
            "StateReason": {
                "Code": "pending",
                "Message": "pending"
            },
            "VirtualizationType": "hvm",
            "CpuOptions": {
                "CoreCount": 1,
                "ThreadsPerCore": 1
            },
            "CapacityReservationSpecification": {
                "CapacityReservationPreference": "open"
            },
            "MetadataOptions": {
                "State": "pending",
                "HttpTokens": "optional",
                "HttpPutResponseHopLimit": 1,
                "HttpEndpoint": "enabled",
                "HttpProtocolIpv6": "disabled",
                "InstanceMetadataTags": "disabled"
            },
            "EnclaveOptions": {
                "Enabled": false
            },
            "PrivateDnsNameOptions": {
                "HostnameType": "ip-name",
                "EnableResourceNameDnsARecord": false,
                "EnableResourceNameDnsAAAARecord": false
            },
            "MaintenanceOptions": {
                "AutoRecovery": "default"
            }
        }
    ],
    "OwnerId": "709024702237",
    "ReservationId": "r-0f9b9c4a2c1903cd4"
}
```

# Créer et associer une adresse IP élastique

1. Créer une adresse IP élastique

```csharp
[Query]

aws ec2 allocate-address

[Result]

{
    "PublicIp": "52.14.153.1",
    "AllocationId": "eipalloc-05e634cb95edd4f18",
    "PublicIpv4Pool": "amazon",
    "NetworkBorderGroup": "us-east-2",
    "Domain": "vpc"
}
```
2. Associer l'adresse IP élastique à la NAT

```csharp
[Query]

aws ec2 associate-address --instance-id i-02361fbd133e1f2e7 --allocation-id eipalloc-05e634cb95edd4f18

[Result]

{
    "AssociationId": "eipassoc-0d49e52004a8c10a1"
}
```