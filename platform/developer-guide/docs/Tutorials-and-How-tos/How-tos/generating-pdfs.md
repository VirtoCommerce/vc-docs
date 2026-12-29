# PDF Generation

This guide provides step-by-step instructions to add support for PDF file generation within your application. By integrating HTML to PDF conversion tools, you can easily generate PDF files from HTML content.

To add support for PDF file generation:

1. Go to [WkHtmlToPdf website](https://wkhtmltopdf.org/downloads.html) to download and install the HTML to PDF conversion tool. Choose the appropriate package based on your operating system.
  
1. Configure process start settings. Ensure the correct settings are configured for starting the conversion tool process. Example settings can be found in `VirtoCommerce.OrdersModule.Tests.ProcessHelperIntegrationTests`.

1. Start the conversion tool process. For example:

     ```cmd
     "c:\Program Files\wkhtmltopdf\bin\wkhtmltopdf" --dpi 300 --page-size A4 --encoding "utf-8" --viewport-size "1920x1080" input.html output.pdf   
     ```


![Readmore](media/readmore.png){: width="25"} [WkHtmlToPdf manual](https://wkhtmltopdf.org/index.html)

The application can now generate PDF files from HTML content.

## Order invoice PDF

The Order module creates the [invoice PDF](/platform/user-guide/latest/order-management/managing-documents#get-invoice-pdf) itself, so you do not need to install a separate tool. With Order module 3.1030.0 and higher, each conversion runs in a separate process. Configure it in the `HtmlToPdf` node:

```json title="appsettings.json"
"HtmlToPdf": {
  "ViewportSize": "1920x1080",
  "DPI": 300,
  "DefaultEncoding": "utf-8",
  "MinimumFontSize": 10,
  "PaperSize": "A4",
  "ConversionTimeout": "00:10:00",
  "MaxConcurrentConversions": 4
}
```

| Key | Default value | Description |
| --- | --- | --- |
| ViewportSize | 1920x1080 | The size of the page area used to render the HTML. |
| DPI | 300 | The resolution of the PDF. |
| DefaultEncoding | utf-8 | The encoding of the HTML. |
| MinimumFontSize | 10 | The minimum font size. |
| PaperSize | A4 | The paper size. |
| ConversionTimeout | 00:10:00 | The time limit of one conversion. |
| MaxConcurrentConversions | 4 | The number of conversions that can run at the same time. |

Keep in mind that:

* External images, styles, and fonts are not loaded unless you [allow them in the settings](/platform/user-guide/latest/order-management/settings#invoice-settings). Embed images and web fonts in the template as `data:` URIs. Text in a web font that is not loaded can be missing from the PDF.
* In a customized template, pass text values of the order through the `escape` filter, for example `{{ customer_order.status | escape }}`.
* 32-bit Windows is not supported.
* The Order module no longer supplies the `DinkToPdf` library. If your module uses it, add your own reference to the package.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../update-using-patch">← Partial updates using PATCH endpoints </a>
    <a href="../health-checks">Health checks  →</a>
</div>