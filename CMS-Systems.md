A brief overview of certain systems

|Link|Stars|Language|type|
|[[https://github.com/ponzu-cms/ponzu][ponzu cms]]|3.7k|Go|headless cms|
|[[https://github.com/gohugoio/hugo][HUGO]]|3.7k|Go|static site gen|
|[[https://github.com/umbraco/Umbraco-CMS][Umbraco-CMS]]|2k|C#|cms|
|[[https://github.com/django/django][django]]|33.4k|Python|Web framework|
|[[https://github.com/divio/django-cms][django-cms]]|5.7k|Python|CMS|



## Code and Collaboration 

 * https://chiselapp.com free fossil hosting
 * https://gogs.io host git 
 * [[https://gitea.io/][Gitea is a code hosting solution]] written in Go, a community managed fork of Gogs and published under the MIT license.


## Notes on ponzu

On windows i entered `ponzu new cmsponzu` and received the error  `'ponzu' is not recognized as an internal or external command, operable program or batch file.`. 

 This [issue-comment ...9613](https://github.com/ponzu-cms/ponzu/issues/117#issuecomment-293969613)  combined with the reply to look for the _binary in GOPATH/bin_ made it clear that i had to 

 * execute the command `ponzu new cmsponzu` 
 * from inside `%USERPROFILE%\go\bin\` where ponzu.exe is located.  
 * the project was then created `%USERPROFILE%\go\src\cmsponzu` 
 * make sure that your path variable also includes `%USERPROFILE%\go\bin\`  
 * cd to `%USERPROFILE%\go\src\cmsponzu`
 * run ponzu build

### Snippets

 * [test result github on travistravis ](https://travis-ci.org/github-tools/github/jobs/366694798)