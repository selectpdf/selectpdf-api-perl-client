# SelectPdf Online REST API - Perl Client

## HTML To PDF API - Perl Client

SelectPdf HTML To PDF Online REST API is a professional solution that lets you create PDF from web pages and raw HTML code in your applications. The API is easy to use and the integration takes only a few lines of code.

## Features

* Create PDF from any web page or html string.
* Full html5/css3/javascript support, with the Chromium, Blink and WebKit rendering engines.
* Set PDF options such as page size and orientation, margins, security, web page settings.
* Set PDF viewer options and PDF document information.
* Create custom headers and footers for the pdf document.
* Hide web page elements during the conversion.
* Automatically generate bookmarks during the html to pdf conversion.
* Support for partial page conversion.
* Produce tagged, accessible PDF and target a PDF/A, PDF/X or PDF/SiqQ conformance level.
* Create ZUGFeRD / Factur-X hybrid electronic invoices.
* Try it without an API key, with the keyless demo endpoint.
* Easy integration, no third party libraries needed.
* Works in all programming languages.
* No installation required.

Sign up for for free to get instant API access to SelectPdf [HTML to PDF API](https://selectpdf.com/html-to-pdf-api/).

## Pdf Merge API

SelectPdf offers a REST API that can be used to merge PDF documents from local disk or remote url.

## Pdf To Text API

SelectPdf offers a REST API that can be used to extract text from local or remote PDF documents and search in existing PDF documents.

## Electronic Invoicing API

SelectPdf offers a REST API that turns an HTML or URL invoice into a ZUGFeRD / Factur-X hybrid invoice: one PDF/A-3 document with the invoice XML embedded. Profiles MINIMUM, BASIC WL, BASIC, EN 16931, EXTENDED and XRECHNUNG are supported.

## Installation

Download [selectpdf-api-perl-client-1.6.0.zip](https://github.com/selectpdf/selectpdf-api-perl-client/releases/download/1.6.0/selectpdf-api-perl-client-1.6.0.zip), unzip it and run:

```
cd selectpdf-api-perl-client-1.6.0
perl Makefile.PL
make
make test
make install
```

OR

Install SelectPdf Perl Client for Online API via CPAN: [SelectPdf on CPAN](https://metacpan.org/dist/SelectPdf).

```
cpanm SelectPdf
```

OR

Clone [selectpdf-api-perl-client](https://github.com/selectpdf/selectpdf-api-perl-client) from Github and install the library.

```
git clone https://github.com/selectpdf/selectpdf-api-perl-client
cd selectpdf-api-perl-client
perl Makefile.PL
make
make test
make install
```

## Try without an API key (demo mode)

Pass `undef`, `""` or `"demo"` as the key and the client uses the keyless demo endpoint. Demo output is watermarked and capped at 5 pages (a longer document is cut to 5 pages plus a notice page), and it always uses the Chromium engine. Passwords, async conversions and web elements are not available in demo mode: they raise `SelectPdf::DemoUnsupportedException`. Too many requests raise `SelectPdf::DemoRateLimitException`, and private or local addresses raise `SelectPdf::DemoSafetyException`.

```perl
my $client = SelectPdf::HtmlToPdfClient->new(undef);
$client->convertUrlToFile("https://selectpdf.com/", "Demo.pdf");
print "Demo response: " . ($client->isDemoResponse() ? "yes" : "no") . "\n";
```

## Sample Code

```perl
local $| = 1;

use strict;
use JSON;
use SelectPdf;

print "This is SelectPdf-$SelectPdf::VERSION.\n";

my $url = "https://selectpdf.com/";
my $local_file = "Test.pdf";
my $apiKey = "Your API key here";

eval {
    my $client = SelectPdf::HtmlToPdfClient->new($apiKey);

    # set parameters - see full list at https://selectpdf.com/html-to-pdf-api-parameters/
    $client
        # main properties

        ->setPageSize("A4") # PDF page size
        ->setPageOrientation("Portrait") # PDF page orientation
        ->setMargins(0) # PDF page margins
        ->setRenderingEngine('Chromium') # rendering engine
        ->setConversionDelay(1) # conversion delay
        ->setNavigationTimeout(30) # navigation timeout
        ->setShowPageNumbers('False') # page numbers
        ->setPageBreaksEnhancedAlgorithm('True') # enhanced page break algorithm

        # additional properties

        #->setUseCssPrint('True') # enable CSS media print
        #->setDisableJavascript('True') # disable javascript
        #->setDisableInternalLinks('True') # disable internal links
        #->setDisableExternalLinks('True') # disable external links
        #->setKeepImagesTogether('True') # keep images together
        #->setScaleImages('True') # scale images to create smaller pdfs
        #->setSinglePagePdf('True') # generate a single page PDF
        #->setUserPassword('password') # secure the PDF with a password
        #->setWebPageHeight(800)->setWebPageFixedSize('True') # cut the page at a fixed height
        #->setAuthUsername('user')->setAuthPassword('password') # HTTP Basic authentication

        # generate automatic bookmarks

        #->setPdfBookmarksSelectors("H1, H2") # create outlines (bookmarks) for the specified elements
        #->setViewerPageMode(1) # 1 (Use Outlines) - display outlines (bookmarks) in viewer
    ;

    print "Starting conversion ...\n";

    # convert url to file
    $client->convertUrlToFile($url, $local_file);

    # convert url to memory
    # my $pdf = $client->convertUrl($url);

    # convert html string to file
    # $client->convertHtmlStringToFile("This is some <b>html</b>.", $local_file);

    # convert html string to memory
    # my $pdf = $client->convertHtmlString("This is some <b>html</b>.");

    print "Finished! Number of pages: " . $client->getNumberOfPages() . ".\n";

    # response telemetry
    print "Mode: " . $client->getMode() . ", execution: " . $client->getExecutionMode() . ".\n";
    print "Credits remaining: " . $client->getCreditsRemaining() . " / " . $client->getCreditsTotal() . ".\n";

    # get API usage
    my $usageClient = SelectPdf::UsageClient->new($apiKey);
    my $usage = $usageClient->getUsage();
    print("Usage: " . encode_json($usage) . "\n");
    print("Conversions remained this month: ". $usage->{"available"});
};

if ($@) {
    print "An error occurred: $@\n";
}
```

## Accessible PDF and PDF Standards

Produce a tagged, accessible PDF and target a PDF conformance level with the same `SelectPdf::HtmlToPdfClient`. Tagged output requires the Blink or Chromium rendering engine; if you do not set one, the API uses Chromium.

```perl
my $client = SelectPdf::HtmlToPdfClient->new($apiKey);
$client
    ->setTagged('True')
    ->setDocTitle("SelectPdf - accessible sample")
    ->setDocumentLanguage("en-US")
    ->setPdfStandard(SelectPdf::PdfStandard::PdfA3A);
$client->convertUrlToFile("https://selectpdf.com/", "Accessible.pdf");
```

See `samples/accessible-pdf.pl`.

## Electronic Invoices (ZUGFeRD / Factur-X)

`SelectPdf::InvoiceClient` converts an HTML or URL invoice into a PDF/A-3 document with the invoice XML embedded. It needs an API key; the demo endpoint does not create invoices.

```perl
my $client = SelectPdf::InvoiceClient->new($apiKey);
$client
    ->setInvoiceXmlFile("factur-x.xml")
    ->setZugferdProfile(SelectPdf::ZugferdProfile::En16931);
$client->createFromHtmlStringToFile($invoiceHtml, "Invoice.pdf");
```

See `samples/electronic-invoice.pl`.

## Changes

See [Changes](Changes) for the full list. Version 1.6.0 adds accessible PDF and PDF standards, electronic invoices, the keyless demo mode with typed demo exceptions, response telemetry (credits, mode, execution), fixed page size and HTTP authentication.
