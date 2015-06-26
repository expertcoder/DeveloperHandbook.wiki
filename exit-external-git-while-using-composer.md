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
