>Install [git](http://git-scm.com/downloads) client if needed.
Install iojs/node and above mentioned global node modules, them  
Make sure system path has nvmw and node binaries i.e., `C:\<nvmw root>\nvmw\ and C:\<nvmw root>\nvmw\iojs\latest`. 
Install [Ruby](http://rubyinstaller.org/downloads/) and make sure system path has it. 
if you get SSL error while installing __gem__ modules [check here](http://stackoverflow.com/questions/19150017/ssl-error-when-installing-rubygems-unable-to-pull-data-from-https-rubygems-o/27298259#27298259)


How to delete the `node_modules` folder when Windows complains that file or path names are too long?
```bash
mkdir junk
robocopy junk node_modules /MIR
```
>The (empty) ‘junk’ folder can then be deleted in the normal way