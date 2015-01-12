Welcome to the DatabaseEnum wiki!

Usage

1) Copy the DatabaseEnums.tt file into your project

2) Edit the DatabaseEnums.tt file

  2a) Change the ServerName

  2b) Change the DataBaseName

3) Add in Enum and Flags

  3a) Name is the table to pull from

  3b) TextColumn is the column that the enum/flag will parse from (will remove spaces and symbols by regex, mod pattern as needed)

  3c) ValueColumn is the id column that the enum/flag will be set to

  3d) DescriptionColumn is the description that will be set inside the Description decorator