# **Nx Generators:**

Generators can be used with Nx to perform a number of tasks that can help build towards automation in our code. For example, Nx Generators can be used to quickly create scaffolded files for different necessary infrastructure in a project and/or update that infrastructure as the project continues and as necessary. Nx Generators can also be used for tasks such as quickly creating components with the CLI for our React repo, or for creating our own Generators to help work towards automating tasks that are specific to our project.

***

## Benefits of Using Generators:

**Sticking to a set of Patterns in our Code -** By creating templates, it is possible to ensure a set of standards for each set of files generated with an Nx generator.

**Speed and Time Management in our Process -** Nx generators will enable us to strive towards automation in our projects. Consider for instance, repetitive code processes that are the same in a wide range of files or components. It should be possible to create layouts through templates to speed up this process of writing repetitive code. Or consider possible updates to our infrastructure that could perhaps be automated through Nx generators to update without having to do so manually for certain tasks.

**Consistency between Projects in our Monorepo -** One potential issue with a monorepo setup could be issues with code from one project affecting code in another one of our projects. But with generators it is possible to create tags that can help to specify each project and the specifications for each. For instance, using a JavaScript/TypeScript project, you can use a **`.eslintrc.json`** file for configuring linting rules, using specific tags to point to which project each set of linting rules applies for.

***

## On Plugins:

To create generators, you first must create a plugin folder to store your generators. Nx generators are always located with an Nx Plugin folder.
	
**Plugins -** these allow users to customize and add new features to their core application without modifying the original codebase. Within a project, you create a Plugin file, which will hold your generators in a unique location. They are designed to be independent of the core project while also enhancing the project by adding new, unique capabilities that can be utilized.
	
### Creating a Plugin for Nx Generators:

**Format:**

**`nx add @nx/plugin`**

**`nx generate [plugin]:[generator-name] [options]`**

**Example:**

**`nx add @nx/plugin`**

**`nx g @nx/plugin:plugin my-plugin`**

Then you are able to create your own generators, as necessary depending on your project layout.

***

## Generator Types:

You can use the **`nx generate`** command to generate 1.) **Plugin generators**, 2.) **Local generators**, and 3.) **Update generators**:

(If you do not have **`nx`** installed globally, it is possible to use **`npx nx generate`**, **`yarn nx generate`**, or **`pnpx nx generate`**). 

1. ### Plugin Generators:

**Plugin Generators -** are tools used for automating the process of creating plugins for a particular existing framework or platform. (For example, you might use plugin generators to create frameworks for Angular applications, React components, or using Express.js to generate a proxy server).

**Examples of Plugin Generator Commands:**

Generating a React Component:

**`nx generate @nx/react:component mycmp --project=myapp`**

Generating a new Angular application:

**`nx generate @nx/angular:app myapp`**

Generating a Node application:

**`nx generate @nx/node:app myapp`**

**List of Generator References available specifically for React:**

eg.) To create a React application, library, component, etc.
(https://nx.dev/nx-api/react/generators)

2. ### Local Generators:
	


3. ### Update Generators:

***

## Customizing Nx Generator Options:
