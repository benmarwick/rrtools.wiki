## 1. Create a new GitHub repository with nothing in it. 

Create a GitHub account, confirm your email, then go to https://github.com/new or click on the menu in the upper left of your GitHub home page, as you see in the image:

![image](https://user-images.githubusercontent.com/1262179/86439542-9998f300-bcbd-11ea-977c-5866b03e3508.png)


## 2. On the next screen, type in the name of your repository. 

Take care to choose a memorable name that represents your research, such as some keywords from the title of your manuscript. The name needs to follow the rules for R package names: it can contain only ASCII letters, numbers, and ‘.’, it must have at least two characters, it must start with a letter (not a number), and it cannot end with ‘.’. You can add some text in the description field, and set the repo to be private if you wish. Do not 'Initialize this repository with a README' or add any other files on this page, those will interfere with later steps. Click 'Create Repository' when you are finished here. In this example the repository is public, but you can set it to be private if you prefer, the following steps will be the same for public or private repositories.

![image](https://user-images.githubusercontent.com/1262179/86439835-293ea180-bcbe-11ea-81a7-e618113a9fe3.png)

## 3. When your GitHub repository has been created, you will see this page, below. 

Select the URL to this page, and copy it so you can paste it later. In this example the URL is https://github.com/benmarwick/demo. At this point, we are finished with GitHub for now, and we will move to work on RStudio on our computer

![image](https://user-images.githubusercontent.com/1262179/86440146-cef21080-bcbe-11ea-8706-14214c6126bd.png)

## 4. Start RStudio and create a new project

We will download, or clone, our empty GitHub repository into this new project. Click on the new project menu in the upper right to start a new project in RStudio. RStudio projects are helpful because they help us to manage our project's the working directory. This helps to make our project portable (so it works on other computers) and can save a lot of confusion when reading and writing files.

![image](https://user-images.githubusercontent.com/1262179/86441032-66a42e80-bcc0-11ea-83fa-727b84334619.png)

## 5. Select 'Version Control'

![image](https://user-images.githubusercontent.com/1262179/86441093-850a2a00-bcc0-11ea-9ad6-fb6b075457ba.png)

## 6. Select 'Git'

![image](https://user-images.githubusercontent.com/1262179/86441204-aec35100-bcc0-11ea-9f4c-370215d238b7.png)

## 7. Paste in the URL to your new, empty GitHub repository

We recommend you do not change the 'Project directory name'. If this is different from your GitHub repository name it can cause confusion. You can change the subdirectory location to somewhere suitable on your computer (in this example it is ~/Desktop). You should choose a directory that does not already have an RStudio project file in it because that could lead to confusion. Click the Browse button to select a different subdirectory. When you are finished, click the 'Create project' button.

![image](https://user-images.githubusercontent.com/1262179/86441453-15486f00-bcc1-11ea-9bec-975c51bc60f6.png)

## 8. Now we are ready to use rrtools functions to add files and folders to our compendium. 

If you don't see the items beginning with a period (.git, etc.), look in the files panel, click 'More' (next to the gear icon), then 'Show Hidden Files', and then you'll see them.  

![image](https://user-images.githubusercontent.com/1262179/86441982-e4b50500-bcc1-11ea-8a86-b977b1f1ca37.png)

### 9. Load the rrtools package and confirm that you have Git installed

If you do not see a message like this '✔ Git is installed on this computer, your username is Ben Marwick', you need to stop here and download and install Git, and configure it with your name and email address before proceeding. The free online book [Happy Git With R](http://happygitwithr.com/) has details on how to do this.

![image](https://user-images.githubusercontent.com/1262179/86443815-a705ab80-bcc4-11ea-9ca6-2a4ecc06da61.png)

### 10. Run `use_compendium()` in your project directory

This will create some files and folders, and print some messages in the console. You may get a question in the console if it is to overwrite your RProj file, you can answer yes. If you want to edit the DESCRIPTION right away, please take a look at [this chapter](https://r-pkgs.org/description.html#pkg-description) for guidance.

![image](https://user-images.githubusercontent.com/1262179/86444143-2c895b80-bcc5-11ea-9723-629db26fcf9f.png)

### 11. Run `usethis::use_mit_license(copyright_holder = "My Name")` to add a license for your code

To use a different license, replace this line with `usethis::use_gpl3_license(copyright_holder = "My Name")`, or follow the instructions in the usethis package for other licenses.

![image](https://user-images.githubusercontent.com/1262179/86444755-2051ce00-bcc6-11ea-975f-f79823df45a5.png)

### 12. Run `rrtools::use_readme_rmd()` to add a readme to give citation information to users

This also adds two other markdown files: a code of conduct for users CONDUCT.md, and basic instructions for people who want to contribute to your project CONTRIBUTING.md, including for first-timers to git and GitHub.

![image](https://user-images.githubusercontent.com/1262179/86445111-acfc8c00-bcc6-11ea-8eab-1d917f5c5bf0.png)

### 13. Run `rrtools::use_analysis()`

![image](https://user-images.githubusercontent.com/1262179/86446346-aec74f00-bcc8-11ea-8e64-c02e9afbf676.png)











