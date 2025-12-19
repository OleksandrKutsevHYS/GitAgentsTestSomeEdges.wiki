## **About Variables**

**Variables** are a way to **pass data between nodes** in a flow.

They act like named containers that store values (such as text, numbers, or outputs from a node), and they make it possible for different parts of your flow to share and reuse data.

## **Where and how are variables used?**

Variables are used in multiple parts of the flow system: 
* 1. Domain
* 2. Input map
* 3. Output path

## **Summary: Key Rules for Variables**

| Rule | Explanation |
| ----- | ----- |
| Variables must be passed using the **`variables.`** prefix | **`variables.city`, `variables.user_age`,** etc. |
| Input Map connects flow variables to node inputs | Tells the node what values to use |
| Output Variable Path stores a node’s result | Makes it available to future nodes |
| In Project Node prompts, use **`{}`** to insert variables | Example: **`"Hello, {first_name}!"`** |
| In Python code, always access values through **`variables.`** | Not by hardcoding\! |
| Variables are global inside the flow | Once created, they can be used by any future node |

---
## **In this topic:**
[Domain](<../wiki/Domain.md>)

[Input Map](<../wiki/Input-Map.md>)

[Output Variable Path](<../wiki/Output-Variable-Path.md>)

[Passing variables between nodes](<../wiki/Passing-variables-between-nodes.md>)

[Using variables in projects](<../wiki/Using-variables-in-projects.md>)

[Variables in python code (main)](<../wiki/Variables-in-python-code-(main).md>)

[File variables](<../wiki/File-variables.md>)

[Organization-variables](<../wiki/organization-variables.md>)

[Missing Variables](<../wiki/Missing-Variables.md>)