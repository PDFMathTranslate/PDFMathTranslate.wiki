Some questions are frequently asked, so we have provided a list for users who encounter similar issues.  
一些问题经常被问到，所以我们为遇到类似问题的用户提供了一个列表。

## Is GPU required? / GPU 是必须的吗？
- **Q / 问题**:  
Since the program uses artificial intelligence to recognize and extract documents, is GPU required?  
由于程序使用人工智能来识别和提取文件，是否需要 GPU？

- **A / 回答**:  
**GPU is not required.** But if you have a GPU, the program will automatically use it for higher performance.  
**GPU 不是必需的。** 不过，如果您有 GPU，程序将自动使用它以获得更高的性能。


## SSL Error and Other Network Issues / SSL 错误和其他网络问题
- **Issue / 问题**:  
When downloading hugging face models, users in China may get `ValueError: check_hostname requires server_hostname`. For example, in [issue #55](https://github.com/Byaidu/PDFMathTranslate/issues/55), [#70](https://github.com/Byaidu/PDFMathTranslate/issues/70).  
在中国下载 Hugging Face 模型时，用户可能会遇到 `ValueError: check_hostname requires server_hostname`，例如 [issue #55](https://github.com/Byaidu/PDFMathTranslate/issues/55), [#70](https://github.com/Byaidu/PDFMathTranslate/issues/70) 。

- **Solution / 解决方案**:
  - [Use Docker instead / 使用 Docker 替代](https://github.com/Byaidu/PDFMathTranslate#docker).
  - [Update Certificates / 更新证书](https://stackoverflow.com/questions/51925384/unable-to-get-local-issuer-certificate-when-using-requests), as suggested in [issue #55](https://github.com/Byaidu/PDFMathTranslate/issues/55).
