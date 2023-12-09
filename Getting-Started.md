# Parts of a Project
OML projects usually consist of nested OML files (.oml), a catalog file (.xml), and a build file (.gradle).

1. Each OML file describes an ontology, and each ontology has a unique IRI (namespace). OML files are written in textual BNF and they have a mapping by some rule in the catalog file.
2. The catalog file maps OML IRIs to their corresponding file path.
3. Build files contain dependencies of your OML project and side effects of analysis performed on your OML project using OML Rosetta. However, these may be omitted since the minimum that PlantUML needs to function are `my_ontology.oml` ontology files whose imports can all be resolved with `catalog.xml`.

# Create a Project

0. Download [OML Rosetta](https://github.com/opencaesar/oml-rosetta/releases/latest)
1. Create a new project \
a) File -> New -> OML Project
![Screenshot 2023-12-08 162259](https://github.com/mr4002/PlantOML/assets/79605824/01539112-f4a5-4843-b147-4ac9284fc8bf)
b) Set project name then click next \
![Screenshot 2023-12-08 163321](https://github.com/mr4002/PlantOML/assets/79605824/b03a8e23-431c-45ae-8083-16a9bfd048ab)
c) Set the base catalog IRI and the Gradle title and description, then click finish
![Screenshot 2023-12-08 163503](https://github.com/mr4002/PlantOML/assets/79605824/851c866c-c849-42fc-8d2f-286fe4d3d03b)
2. Right-click the created subfolder and select New -> OML Model
3. Create various Vocabularies, Vocabulary Bundles, Descriptions, and Description Bundles
4. Run Gradle build tasks to check for logical consistency in your model
5. Download the directory of your OML project