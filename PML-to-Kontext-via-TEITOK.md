The conversion to PDT to Kontext via TEITOK works in a number of steps:

- There is a TEITOK project for PDT that has all the appropriate settings 
- The TEI/XML files for PDT are kept as separate files in the xmlfiles folder in that project
- Those files are generated from the original PML files (which were copied to the Originals folder in that project) by a script Scripts/pdt2teitok.pl - which converts one file at a time; the whole corpus is converted by a "find":

<code>
find Originals/PDT3.5/data/*/*/*.w -print -exec sudo -u www-data perl Scripts/pdt2tei.pl {} \; > tmp/pdt2tei.log &
</code>

- The script starts from the .w file, and extracts all the tokens from there, it then proceeds to the m-layers if it exists, to find all the information about sentences and morphosyntax, and then on to the .a and .t layers to get even more info from there. All this info is stored in a single TEI/XML file.

Once the TEITOK corpus is in place, the CQP and Kontext corpora are built by Scripts/recqp.pl which does

- Based on the Resources/settings.xml, the individual XML files are then exported to a CQP corpus with all the attributes we defined to export

- Use cwb-export to export the CQP corpus we created to a VRT format (and clean certain problems in there)

- Use compilecorp to create the manatee corpus from the VRT file