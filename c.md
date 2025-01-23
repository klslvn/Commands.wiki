# certbot
renew --dry-run to check if cert renewal will work as expected
# certmgr.msc
to open certificate wizard in Windows
# chef
env - to print the environment variable associated with the chef<br>

exec<br>
&emsp;ruby<br>
&emsp;&emsp;-c cookbooks/COOKBOOK/recipes/RECIPE.rb - to check syntax errors in the recipe<br>
&emsp;rubocop RUBY_PROGRAM - to inspect the code<br>
&emsp;foodcritic COOKBOOK_PATH<br>
&emsp;rspec - executes all recipes in cookbooks/COOKBOOK/spec/unit/recipes<br>

gem<br>
&emsp;install LIBRARY_NAME - to install a specific ruby gem<br>

generate<br>
&emsp;cookbook<br>
&emsp;recipe<br>
&emsp;template<br>

shell-init - to initialize the shell to use chefDK ruby as primary<br>

-E - to specify the environment during bootstrap<br>
-v - to see the version
# chef-client
PROGRAM.rb<br>
--local-mode / -z - to execute locally<br>
--runlist “COOKBOOK::RECIPE”<br>
-r “recipe[COOKBOOK_1::RECIPE_1],recipe[COOKBOOK_2::RECIPE_2]”<br>
-r “recipe[COOKBOOK]” - apply default recipe default.rb in mentioned cookbook
# crictl
CLI for CRI compatible containers<br>
logs CONTAINER - to view the logs<br>
ps -a - to list the containers if api server is unreachable
# crontab
-e - edit<br>
-l - list
# curl
-H HEADER<br>
-L - follow redirection<br>
-s - silent, do not display progress meter<br>
-S - Show error<br>
-k - insecure<br>
-o FILE - to output into a file<br>
-u USER:PASSWORD<br>
-v - verbose<br>
-X POST<br>
URL

code . to open files in the current directory in visual code editor