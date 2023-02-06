# What is DigitallPower CLI?

DIGITALLPOWER - the dotnet tool for the PowerPlatform from DIGITALL.
A swiss army knife for all ALM issues where PAC still has weaknesses.

Currently focusing the requirements of DIGITALL in the development, deployment and operation of PowerPlatform solutions.

With the goal of universally helping the community.

## Install DigitallPower CLI

```dotnetcli
dotnet tool install -g dgt.power
```

## Update DigitallPower CLI

```dotnetcli
dotnet tool update -g dgt.power
```

## Uninstall DigitallPower CLI

```dotnetcli
dotnet tool uninstall -g dgt.power
```

# Commands

This table lists the ommands used in the DigitallPower CLI.

|Command|Description|
|-------|-----------|
|[dgtp profile](commands/profile.md)|Managed authentication profiles.|
|[dgtp analyze](commands/analyze.md)|Analyse specific Dataverse Artefacts.|
|[dgtp codegeneration](commands/codegeneration.md)|Generates .cs, .ts and metadata.xml modelfiles for Dataverse.|
|[dgtp export](commands/export.md)|Export specific Dataverse Artefacts.|
|[dgtp import](commands/import.md)|Import specific Dataverse Artefacts.|
|[dgtp maintaince](commands/maintaince.md)|Handles Authentication.|
|[dgtp push](commands/push.md)|Import assembly Dataverse Artefacts.|

> For the complete list of supported commands run the `dgtp` command or `dgtp` \<subcommand> - for example: `dgtp codegeneration`.