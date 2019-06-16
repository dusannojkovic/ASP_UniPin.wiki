![Struktura](https://user-images.githubusercontent.com/25158653/59569811-134c4780-908f-11e9-88d2-f271172aca33.png)

*     EfDataAccess imace referencu ka Domenu
*     EfCommand imace referencu ka Aplikacionom sloju i EfDataAccess sloju,
*     Domenski sloj je nezavistan i nema referencu ni prema kome
*     Aplikacioni sloj nema referencu ni prema kome
*     Aplikacije Web i Api Aplikacija imace reference prema Aplikacionom sloju, EfCommands sloju i EfDataAcces sloju
