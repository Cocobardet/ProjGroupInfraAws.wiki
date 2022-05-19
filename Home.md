# Initialiser AWS

1. Installer le client AWS en cliquant [ici](https://aws.amazon.com/fr/cli/)

2. Configurer AWS en ligne de commande

```csharp
[Query]

aws configure

[Result]

AWS Access Key ID [VotreID]:
AWS Secret Access Key [VotreClé]:
Default region name [VotreRegion]:
Default output format [None]:
```

# Créer un VPC en ligne de commandes

Pour créer un VPC il faut d'abord avoir initialisé AWS

1. Créer un VPC 

```csharp
[Query]

aws ec2 create-vpc --cidr-block AdresseIPVoulue/MasqueDeSousReseauVoulu

[Result]

{
    "Vpc": {
        "CidrBlock": "AdresseIPVoulue/MasqueDeSousReseauVoulu",
        "DhcpOptionsId": "dopt-098d6841ddf6d32fe",
        "State": "pending",
        "VpcId": "vpc-02976f7088fc00e68",
        "OwnerId": "VotreId",
        "InstanceTenancy": "default",
        "Ipv6CidrBlockAssociationSet": [],
        "CidrBlockAssociationSet": [
            {
                "AssociationId": "vpc-cidr-assoc-02045f79b8dbbbaa7",
                "CidrBlock": "AdresseIPVoulue/MasqueDeSousReseauVoulu",
                "CidrBlockState": {
                    "State": "associated"
                }
            }
        ],
        "IsDefault": false
    }
}
```