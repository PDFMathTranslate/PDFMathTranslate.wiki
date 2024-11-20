Some questions are frequently asked, so we have provided a list for users who encounter similar issues.

## SSL Issues and Other Network Issues
- **Issue**: when downloading hugging face models, users in China may get `ValueError: check_hostname requires server_hostname`. For example, in [issue #55](https://github.com/Byaidu/PDFMathTranslate/issues/55), [#70](https://github.com/Byaidu/PDFMathTranslate/issues/70) 
- **Solution**:
  - [Use Docker instead](https://github.com/Byaidu/PDFMathTranslate#docker)
  - [Update Certificates](https://stackoverflow.com/questions/51925384/unable-to-get-local-issuer-certificate-when-using-requests), as suggested in [issue #55](https://github.com/Byaidu/PDFMathTranslate/issues/55)