Back to [[Home]]

# Parts of a Project
OML projects usually consist of nested OML files (.oml), a catalog file (.xml), and a build file (.gradle).

1. Each OML file describes an ontology, and each ontology has a unique IRI (namespace). OML files are written in textual BNF and they have a mapping by some rule in the catalog file.
2. The catalog file maps OML IRIs to their corresponding file path.
3. Build files contain dependencies of your OML project and side effects of analysis performed on your OML project using OML Rosetta. However, these may be omitted since the minimum that PlantUML needs to function are `my_ontology.oml` ontology files whose imports can all be resolved with `catalog.xml`.

# Clone a Project

To work with an existing project, say from [openCAESAR](https://github.com/orgs/opencaesar/repositories), clone it into your local workspace.

# Create a Project

Alternatively to the method shown below, we provide a skeleton [starter project](https://github.com/MitchellParker/starter-oml-project) for if you are not interested in going through Rosetta, though using Rosetta for a new OML project is highly recommended.

0. Download [OML Rosetta](https://github.com/opencaesar/oml-rosetta/releases/latest)
1. Create a new project \
a) File -> New -> OML Project \
b) Set project name, then click next \
c) Set the base catalog IRI and the Gradle title and description, then click finish \
![Screenshot 2023-12-08 162259](https://github.com/mr4002/PlantOML/assets/79605824/01539112-f4a5-4843-b147-4ac9284fc8bf)
![Screenshot 2023-12-08 163321](https://github.com/mr4002/PlantOML/assets/79605824/b03a8e23-431c-45ae-8083-16a9bfd048ab)
![Screenshot 2023-12-08 163503](https://github.com/mr4002/PlantOML/assets/79605824/851c866c-c849-42fc-8d2f-286fe4d3d03b)
2. Create an ontology \
a) Right-click the created subfolder and select New -> OML Model \
b) Set the ontology kind and namespace, then click finish \
c) Edit the ontology to your heart's desire \
![Screenshot 2023-12-08 164954](https://github.com/mr4002/PlantOML/assets/79605824/7118507d-8c3a-477e-bc99-7169510dbc58)
![Screenshot 2023-12-08 164640](https://github.com/mr4002/PlantOML/assets/79605824/74b1495f-e1b2-4393-83df-2962ba43ebee)
3. Repeat step 2 to create various Vocabularies, Vocabulary Bundles, Descriptions, and Description Bundles
4. Run Gradle build tasks to check for logical consistency in your model \
a) Window -> Show View -> Other \
b) Gradle -> Gradle Tasks & Gradle Executions -> Open \
c) Your project -> verification -> check \
![Screenshot 2023-12-08 170026](https://github.com/mr4002/PlantOML/assets/79605824/5f39024d-2176-4c89-a1c3-1c281fc5fd01)
![Screenshot 2023-12-08 170124](https://github.com/mr4002/PlantOML/assets/79605824/d089246d-7ace-4488-a8ef-e2c7a0fd4fe1)
![Screenshot 2023-12-08 170738](https://github.com/mr4002/PlantOML/assets/79605824/4dbde020-0323-4460-8164-37fde82d1196)
![Screenshot 2023-12-08 170820](https://github.com/mr4002/PlantOML/assets/79605824/4b20bf5f-457a-4556-bd50-7364db9681ec) \
Now your OML project is ready to go! Proceed to [[using PlantOML|Getting Started: Using PlantOML]]

Back to [[Home]]