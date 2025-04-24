## Before you start development

- You need to get edit acess to the Greta repositories. For more detail, please refer to [[Github repository]]
- For ISIR members supervised by Catherine, you can find installers in the google drive of the Greta account (greta.sorbonne@gmail.com). Once you login, you can find them in [Mon Drive > Data > installers])

## When you modify Greta platform

- When you use non-Java programs, such as one in Python, it should be placed in `bin\Common\Data`.
- Try not to modify the master branch directory. For more details, please check [[Github repository]]
- Try to separately use both the interface class and the actual implementation class, making it more reusable. Especially in Greta platform, you don't have to define connections in `bin\Modular.xml` when you extend an existing interface class.
- Try not to add new functionality in core modules (e.g., Behavior realizer). It makes the structure complicated and makes it difficult to find where the functionality is. So try to copy the Java project and rename it and customize it for the new functionality. If you do need to change it directory, please pay extra careful attention to keep the competibility with other modules.
- When you add new modules
  - you **should** create new wiki pages
  - add them in the sidebar in the wiki
  - **update** `README.md` in the project root directory.
- Do not forget to update version information
  - version should be in the format of `v[MAJOR].[MINOR].[PATCH]`
    - `MAJOR`: large architecture updates
    - `MINOR`: small updates (e.g., add new modules)
    - `PATCH`: bug fixes
  - Update the following files
    - `VERSION` file in the repo root directory
    - repository tag to the release commit

## Others
- Recommend to read the following coding guidelines
  - Python
    - [PEP 8](https://peps.python.org/pep-0008/)
    - [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
  - Java
    - [Code conventions for Java programming language](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html)
    - [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
