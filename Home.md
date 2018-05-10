# Welcome to the How To Build a Website Wiki!

### We are going to build a static web site using GO, HTML5, CSS3, Polymer 3.0, TypeScript, and Webpack on GitHub.
I am using Windows 10 Professional so if you are using Mac or Linux, you may have to adapt a bit.

[What is GitHub Pages?](https://help.github.com/articles/what-is-github-pages/)
GitHub can serve static pages from personal, organizational, or project repos. Mark down files can be processed automatically by GitHub using Jeckal to apply a template and create a static web site. Hugo is a GO program that can create static files from mark down but we will not be using it today. 

What we will be doing is to use the advanced templating capabilities in GO to create the source html files that Polymer will encapsulate in a static app. 

## Install Tools
### Install GO
[Getting Started with The Go Programming Language](https://golang.org/doc/install)

### Remove old Polymer, install new Polymer.
[Polymer 3.0 Tools Update](https://www.polymer-project.org/blog/2018-04-12-polymer-3-tools-update.html)
```
npm uninstall -g polymer-cli
npm install -g polymer-cli@next
```
## Create Repository
### Create a GitHub repository

### Configuring publishing source
* Create a /docs/index.html file in the repository containing the one line `Hello World!`.
* Create a /docs/CNAME file containing your custom domain.

[Configuring a publishing source for GitHub Pages](https://help.github.com/articles/configuring-a-publishing-source-for-github-pages/)
