# Article example

Here is the example cited in PeNTIOS article. For generate the same images and conditions declared in paper please follow the instructions below. 

1. Generating "superpathway of glucose fermentation" SBML file

Line command:
``` 
perl PeNTIOS.pl --PathwayName "superpathway glucose fermentation" --expression_file expression_superglu.txt --output_file output_superglu --auxiliar_reactions new_reactions.txt
```
* The files `expression_superglu.txt` and `new_reactions.txt` can be accessed in `PeNTIOS/article_example/` repository.

In this example we need to add extra reactions to compare ethanol and glycerol production during glucose consumption.

2. Import in Snoopy2


