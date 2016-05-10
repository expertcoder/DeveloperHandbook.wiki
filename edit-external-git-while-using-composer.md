#How to edit and commit an external Git Project which you are also using in composer.json

###Background

You may be working on an application, which would have its own git repository. You are also the owner or a contribute to another library which is been used by the your application (You are including your library via composer.json). You may want to make changes to the library, however it would be impractical to have to push the library, and then do a composer update to download the changes.

There may be several solutions to solving this problem, one I have seen involved Git Submodules, however this seems like a tedious and overly complex solution. I have tried to come up with a simpler solution.

###Solution

Lets assume the external library you want to both use and contribute code to at the same time is https://github.com/realtyhub/InvoicePainterBundle 

In your terminal try the following

````
#Change directory to the location of the library (The vendors folder where composer will have placed it)
cd vendors/realtyhub/invoice-painter-bundle
ls -la
````

You should see a ````.git```` folder there. If there is not a ````.git```` folder, then this means that composer has simply downloaded file from the library Git repo, we want composer to clone the repo instead (That way we can push back to the repo)

If no ````.git```` folder please try
````
./composer.phar update realtyhub/invoice-painter-bundle --prefer-source
````
For more info: [http://moquet.net/blog/5-features-about-composer-php/](http://moquet.net/blog/5-features-about-composer-php/)


Once you have the git project working and checkout, try

````
#Make sure you are in the directory of the library in the vendors folder
cd vendors/realtyhub/invoice-painter-bundle
git status
git branch
````

This will display some information. If it states that the head is detached, you can try:

````
git push --set-upstream origin realtyhub
````


You might experience more problems when attempting to push, such as "Please make sure you have the correct access rights and the repository exists.".

I got around this by using ssh aliasing (think ~/.ssh/config ). SSH aliasing is beyond the scope of this article, but a quick overview:
````
#~/.ssh/config
Host github-realtyhub
  User git
  Hostname github.com
  PreferredAuthentications publickey
  IdentitiesOnly yes
  IdentityFile ~/.ssh/github-realtyhub
````

Once you have SSH aliasing setup, you can try something like:

````
git push git@github-realtyhub:realtyhub/InvoicePainterBundle.git master:master
# "realtyhub-github" is the ssh alias found in ~/.ssh/config
````

Or, you should be able to change things so git is pushing via the SSH Alias by following instructions here https://help.github.com/articles/changing-a-remote-s-url/#switching-remote-urls-from-ssh-to-https

For more info: [http://stackoverflow.com/questions/15551409/how-to-change-git-ssh-user-for-a-remote-push-temporarily](http://stackoverflow.com/questions/15551409/how-to-change-git-ssh-user-for-a-remote-push-temporarily)

###Gotcha

After editing your external library, don't forget to run composer update on your main project, otherwise composer.lock will be pointing to an older version of your library.