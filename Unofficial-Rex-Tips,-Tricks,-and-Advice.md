**Rex is a great time saver. Unfortunately, it's its documentation is rather disjointed and cryptic. This page isn't a substitute for the official documentation but tries to fill in some gaps and offer some big picture ideas and fine-grained recipes to get you productively using the Rex framework faster than you would otherwise.**

## Tip #1: Learn Rex's typical use case and set up a dedicated directory for all your Rex tasks
Because Rex is a framework, it can be a little confusing to know what it's typical use case is. So let's spell it out:

1. You should have one dedicated directory on your hard drive for your rex tasks.
2. Inside this directory, you will have a file called `Rexfile`.
3. You can throw all your tasks into this one Rexfile. But don't do that because it'll probably be a huge maintenance headache as it grows insize
4. Instead, you should create modules in your rex directory for your tasks. Each module should have a collection of related tasks. For example, you might have a module in this directory called `Local::Network::Configuration` which contain tasks related to managing your local network. You might have another directory called `Web::Servers::Mail` for administering mail servers.
5. Create a module with the following command:
`rexify Your::Module::Name --create-module`. If your Rexfile already exists, your modules will be placed inside a `lib` directory. If the Rexfile hasn't been created yet, your modules will be placed directly into the current directory.
6. Repeat step 5 for each of your modules.
7. Edit/create your Rexfile. For each module you added and want to access with the rex command, place `require Your::Module::Name;` at the top. Also be sure you have `use Rex` along with any `-feature` import argument [per the documenation.](https://www.rexify.org/docs/guides/feature_flags.html)  
8. Add your tasks to the `__module__.pm` automatically generated for you inside the last directory of each module. You can safely delete the meta.yml file. It's not needed with newer versions of Rex.
9. Now, `rex <command>` can access and task from inside each of the module directories you just created.
10. By default, you must qualify the tasks with the module name like so:
`rex Your:Module:name:task_name`
Note the single colon, not double colon, between each of the path segments. Note also that when tasks are called by another task, they must also used this notation for fully qualifying a task name. 
11. The good news is you don't have to fully qualify the task names if you are careful about avoiding namespace clashes by ensuring your tasks have unique names across all your different `__module__.pm` files which contain your tasks. To pull this off, simply remove the `package Your::Module::Name;` line form the `__module__.pm` file in each of your modules.