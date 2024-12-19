🚧 This page is under construction 🚧   
🚧 本页面正在建设中 🚧 
  
***

Thank you to all contributors! We couldn't have reached the top of GitHub's trending list without your support.  
感谢所有贡献者！没有你们的支持，我们不可能登上 GitHub 的热门榜首。  

To enhance the quality of contributions, as suggested in [Issue #145](https://github.com/Byaidu/PDFMathTranslate/issues/145), we are drafting a contribution guide.  
正如 [Issue #145](https://github.com/Byaidu/PDFMathTranslate/issues/145) 所建议的，为了提高项目协作质量，我们正在起草一份贡献指南。

## Pull Request / 拉取请求
A standard PR should provide a brief description of the functionality and label the main modification modules involved as well as the (potentially) disruptive changes.  
一份标准的 PR 应当对功能进行简要说明，并标注主要涉及的修改模块以及（潜在的）破坏性变更。  

For example:
例如： 

- **[In English]**
> **Description:** In this PR, I add a feature that [allowing users translate multiple PDF files.  
> **Changes:**  
> - Cli now accepts parameter `--files` with a list as its value
> - Gui now lets you specify as a `string`  
>
> **Breaking Change:** No  

- **[中文版本]**
> **描述：** 在这个 PR 中，我添加了一个功能，以允许用户翻译多个 PDF 文件。  
> **主要更改：**  
> - CLI 现在接受参数 `--files`，其值为列表  
> - GUI 现在允许您指定为 `string`  
>
> **破坏性更改：** 无  

Before creating a PR, please make sure that your forked repository has [enabled GitHub Actions](https://docs.stackhawk.com/getting-started/javaspringvulny-gh-actions/enable-gh-actions-workflows.html) and all tests have been passed on your edits.  
在创建 PR 之前，请确保您的分叉仓库已 [启用 GitHub Actions](https://docs.stackhawk.com/getting-started/javaspringvulny-gh-actions/enable-gh-actions-workflows.html) 且您的修改已通过所有测试。  

The title of the PR should comply with the Git message specification described in the next section.  
PR 的标题应当符合下节所述的 Git 消息规范。

## Git Message / Git 消息
In this project, most active developers are using [*Semantic Commit Messages*](https://www.conventionalcommits.org/en/v1.0.0/), which are structured as `<type>(<scope>): <subject>`.  
在这个项目中，大多数活跃的开发者正在使用 [语义化的提交消息 (*Semantic Commit Messages*)](https://www.conventionalcommits.org/en/v1.0.0/)，结构如下 `<type>(<scope>): <subject>`。  

For instance,  
例如：  
 
```
feat: add hat wobble
^--^  ^------------^
|     |
|     +-> Summary in present tense.
|
+-------> Type: chore, docs, feat, fix, refactor, style, or test.
```

Although pull requests for the project allow discussions in Chinese and accept Chinese as an optional language for explanations, the titles of PRs and Git commit messages **must** be in English.  
尽管项目的拉取请求允许使用中文讨论并接受中文为可选语言加以解释，但是拉取请求的标题和 Git 提交信息 **必须** 使用英文。  

## Code Style / 代码风格
In this project, all code must follow black style and pep8 specifications; and pass [automated continuous integration checkout](https://github.com/Byaidu/PDFMathTranslate/blob/550025134a08b18cf507839fa698404179698990/.github/workflows/python-build.yml#L27).    
在本项目中，所有的代码必须遵循 black 风格和 flake8 规范，并通过 [自动化的持续集成检验](https://github.com/Byaidu/PDFMathTranslate/blob/550025134a08b18cf507839fa698404179698990/.github/workflows/python-build.yml#L27)。  
* [Black Style](https://black.readthedocs.io/en/stable/the_black_code_style/current_style.html)  
* [Flake8](https://flake8.pycqa.org/en/latest/) w/ E203,E261,E501,W503,E741 ignored  

Also, it is important to note that variable names, method names, and class names in this project should follow the [PEP8 naming convention](https://peps.python.org/pep-0008/#function-and-variable-names), with main points listed as follows:  
同时，需要特别指出的是，本项目的变量名称、方法名称和类名应当遵循 [PEP8 命名规范](https://peps.python.org/pep-0008/#function-and-variable-names)。我们在这里列出要点如下：  
- Variable names, function names and class names should all have English semantics and must not use Chinese, Chinese pinyin or other language symbols. / 变量名称、方法名称和类名均应具备英文语义，不得使用中文、中文拼音或其他语言符号。
- Variable and function names should be lowercase, with words separated by underscores as necessary to improve readability, such as `long_func_name`. / 变量名称、方法名称使用小写并在遇到长方法名时使用 `_` 分割英文单词，如 `long_func_name`。
- For variable and functions, `mixedCase` is allowed only in contexts where that’s already the prevailing style (e.g. threading.py), to retain backwards compatibility. / 对于变量名称和方法名称，（`mixedCase`）仅允许在已经是主流风格的上下文中使用（例如 threading.py），以保留向后兼容性。
- Class names should normally use the `CapWords` convention. / 类名通常应使用驼峰命名（`CapWords`）约定。


## Writing Docs / 撰写文档
- Any functional changes need to be updated in the README.MD document with corresponding explanations, as well as recent updates to the project. / 任何功能性变更均需要在 README.MD 文档中更新相应说明，以及近期更新项目。
- Any document content should be available in both English and Chinese (Japanese and other languages are optional). / 任何文档内容应当同时具备英文和中文两种语言（日语和其他语言可选）
- Mixed Chinese and English should comply with the [typographical conventions](https://github.com/sparanoid/chinese-copywriting-guidelines). / 中英文混排应当遵守 [排版规范](https://github.com/sparanoid/chinese-copywriting-guidelines)
- *However, if you are not able to compile a bi/multi-lingual document, please contact any of [the active contributors](https://github.com/Byaidu/PDFMathTranslate#contributors) for help. / 然而，如果您无法编译双语或多语种文档，请联系任何 [活跃贡献者](https://github.com/Byaidu/PDFMathTranslate#contributors) 寻求帮助。  

## Project structure / 项目结构
Here is the translation in a markdown list format:

- **cache.py**  
  Cache translation

- **translator.py**  
  Provides multiple translation services

- **doclayout.py**  
  Provides onnx/torch models

- **converter.py**  
  - Parses the original page, splits it into different paragraphs, and parses formulas  
  - Translates and caches paragraphs, calling translator and cache  
  - Layouts the new page, inserting formulas into translated paragraphs  
  - Returns the new instruction stream of the page

- **high_level.py**  
  - Parses the layout, calling doclayout  
  - Parses the page collection, calling converter  
  - Returns the new instruction stream of the page collection

- **pdf2zh.py**  
  - Parses command line  
  - Inserts new fonts to support CJK rendering  
  - Parses the document, calling high_level  
  - Inserts the new instruction stream of the page collection  
  - Arranges bilingual document pages

- **gui.py**  
  Provides a user interface, configurable recaptcha

- **\*.py**  
  Other files inherit from pdfminer to parse instruction streams, with minimal changes needed. The license is located in docs

## How to report an issue or request for a feature / 如何报告问题或请求功能

Please refer to [Issue Templates](https://github.com/Byaidu/PDFMathTranslate/tree/main/.github/ISSUE_TEMPLATE).  
请参阅 [议题模板](https://github.com/Byaidu/PDFMathTranslate/tree/main/.github/ISSUE_TEMPLATE)。