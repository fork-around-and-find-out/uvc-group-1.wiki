To make sure that our services can run at all and don't get accidentally broken, we seet up a workflow to check that on push and pull request. This is the most basic and foundational workflow we can have as it checks if our services are 'alive'. It also lints the services to make sure there are no glaring code quality issues with them.

Here's how it works:

- The matrix represents the services that the workflow has to 'loop through' to check them.
- Then we have the working directory which is set to the directory of the microservice.
- On a virtual machine, the dependencies are installed (with a clean install). Node 24 is used since that is the requirement stated in the package.json.
- Then linters are run. For now we only have eslint in every service.
- Lastly, the services are built.
