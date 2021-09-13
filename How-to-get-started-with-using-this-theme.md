(1) First, make sure you have Hugo installed: https://gohugo.io/getting-started/installing/

(2) After that, you should create a new Hugo site. To do that, locally on your machine open a terminal and type the following command
`hugo new site name-of-project`
If this command is succesful you should see something like the following:
`Congratulations! Your new Hugo site is created in /Users/francopestilli/git/tacademia-tests/name-of-project.

Just a few more steps and you're ready to go:

1. Download a theme into the same-named folder.
   Choose a theme from https://themes.gohugo.io/ or
   create your own with the "hugo new theme <THEMENAME>" command.
2. Perhaps you want to add some content. You can add single files
   with "hugo new <SECTIONNAME>/<FILENAME>.<FORMAT>".
3. Start the built-in live server via "hugo server".

Visit https://gohugo.io/ for quickstart guide and full documentation.
(base) francos-mbp:tacademia-tests francopestilli$`

(3) After creating a new Hugo site, we can add the tacademia theme to your site so that you can start editing the site. To do this, type the following command in a terminal [make sure you are inside the folder where your Hugo site was created above, see (2)]: 
`git submodule add https://github.com/PESTILLILAB/tacademia.hugo.git themes/tacademia.hugo`
