[![](https://github.com/barsnes-group/peptide-shaker-online/wiki/images/screen1.png)](https://github.com/barsnes-group/peptide-shaker-online/wiki/images/screen1.png) 

## Galaxy user key
Before you start using PeptideShaker Online, You will need to get a Galaxy user API key. Although PeptideShaker Online allows you to execute tasks anonymously, your data would be shared and mixed with any other person using the application. So, apart from testing purposes, before running tasks it is highly recommendable to use a specific user in order to have your own data history and be able to manage it and execute tasks associated only to your user. 

### Generate a user API key
Once you have registered your user using the _register user form_ of your Galaxy GUI instance (please note that this user should not be the same as the user configured for managing the Galaxy instance, and in this case should not have admin permissions either), you will have to generate an API key for it. API keys allow to use your Galaxy user account programatically without sharing your private password to anyone. This can be easily done when logged with your user, accessing to your user preferences and clicking over "Manage API Key" - "Create a new Key".

Please keep this key in a safe place and now access with your browser to your PeptideShaker Online website.
Once the initial PeptideShaker Online page is shown, you will see that the bottom-right button is "Galaxy Login". After clicking on it you have to introduce the previously generated Api Key in the pop-up window, and once you click on "Login" button you will be returned to the initial PeptideShaker Online page logged with your Galaxy user ready to use all its functionalities.

## Uploading input files
After users successfully log in with the private API key, users can upload their own FASTA files and spectrum files through the [Search tab](https://github.com/barsnes-group/peptide-shaker-online/wiki/images//screen2.png). 
Currently, the supported Spectrum input is **mgf** or **mzML** files for identification and **Thermo raw** files for both identification and quantification.

## Visualizing local processed data files 
Users can upload and visualize their own processed data files using the  [Upload Your Own Project Files sub tab](https://raw.githubusercontent.com/wiki/barsnes-group/peptide-shaker-online/images/screen6.png) that is located under **Visualize Data tab**. Users need to upload **FASTA, Proteins, and  Peptides files**. Please use [Sample Files](https://raw.githubusercontent.com/wiki/barsnes-group/peptide-shaker-online/files/sample_files.zip) as a template for formats and the headers.  