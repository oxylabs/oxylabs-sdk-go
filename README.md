# Oxylabs Go SDK

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

> **Before you start:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. This SDK wraps Web Scraper API and is kept for customers who already use it. If you are new to Oxylabs, start with [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877) instead.

This is a Go SDK for the [Oxylabs](https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877) [Scraper APIs](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877#getting-started).

This will help simplify integrating with Oxylabs's APIs, which can help you with retrieving search engine results (SERP), eCommerce data, real estate data, and more.

The Go SDK provides you with several benefits over using the raw APIs directly:

- **Simplified Interface**: abstracts away complexities, offering a straightforward user interface for interacting with the Oxylabs SERP API.
- **Automated Request Management**: streamlines the handling of API requests and responses for enhanced efficiency and reliability.
- **Error Handling**: provides meaningful error messages and handles common API errors, simplifying troubleshooting.
- **Result Parsing**: streamlines the process of extracting relevant data from SERP results, allowing developers to focus on application logic.

- [What is the Oxylabs Go SDK?](#what-is-the-oxylabs-go-sdk)
- [Requirements](#requirements)
- [Authentication](#authentication)
- [Installation](#installation)
- [Usage](#usage)
- [Integration Methods](#integration-methods-2)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Additional Resources](#additional-resources)
- [Contacts](#contacts)

## What is the Oxylabs Go SDK?

A Go wrapper around [Oxylabs Web Scraper API](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877). It replaces hand-built payloads and polling
loops with typed calls: choose a source, pass a query or URL, and read the parsed result.

It covers all three ways of talking to the API — **Realtime** (send and wait), **Push-Pull** (submit
and collect later) and the **Proxy Endpoint** (point an existing HTTP client at Oxylabs) — along with
dedicated parsers for supported targets and custom parsing instructions for anything else.

## Requirements

- Go 1.21.0 or above.

You can check your go version by running the following command in your preferred terminal:

```sh
go version
```

If you need to install or update go you can do so by following the steps mentioned [here](https://go.dev/doc/install).

## Authentication

You will need an Oxylabs API username and password which you can get by signing up at [oxylabs.io](https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877). You can check things out at [Web Scraper API](https://oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877).

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## Installation

```bash
go get github.com/oxylabs/oxylabs-sdk-go
```

## Usage

Start a local Go project if you don't have one:

```bash
go mod init
```

Install the package:

```bash
go get github.com/oxylabs/oxylabs-sdk-go
```

### Quick Start

```go
package main

import (
	"fmt"

	"github.com/oxylabs/oxylabs-sdk-go/serp"
)

func main() {
	// Set your Oxylabs API Credentials.
	const username = "username"
	const password = "password"

	// Initialize the SERP realtime client with your credentials.
	c := serp.Init(username, password)

	// Use `google_search` as a source to scrape Google with adidas as a query.
	res, err := c.ScrapeGoogleSearch(
		"adidas",
	)
	if err != nil {
		panic(err)
	}

	fmt.Printf("Results: %+v\n", res)
}
```

### Integration Methods

There are three integration method for the Oxylabs SERP API, each exposed via different packages:

- Realtime (Sync) - `serp.Init(username, password)`
- Push-Pull (Async) - `serp.InitAsync(username, password)`
- Proxy Endpoint - `proxy.Init(username, password)`

Learn more about integration methods [on the official documentation](https://developers.oxylabs.io/products/web-scraper-api/integration-methods?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877) and how this SDK uses them [here](#integration-methods-1).

### Sources

The Oxylabs SERP API scrapes according to the source provided via the API.

There are currently two search engines you can scrape with the Oxylabs SERP API, each with different sources.

| Search Engine | Sources
| ------------- | --------------
| **Google**    | `google`, `google_search`, `google_ads`, `google_hotels`, `google_travel_hotels`, `google_trends_explore`, `google_lens`
| **Bing**      | `bing`, `bing_search`

In the SDK you'll just need to call the relevant function name from the client.

For example if you wish to scrape Google with `google_search` as a source:

```go
res, err := c.ScrapeGoogleSearch("football")
```

### Query Parameters

Each source has different accepted query parameters. For a detailed list of accepted parameters by each source you can head over to hhttps://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877#request-parameter-values.

By default, scrape functions will use default parameters. If you need to send specific query parameters, here is an example of how to do it:

```go
res, err := c.ScrapeGoogleSearch(
	"football",
	&serp.GoogleSearchOpts{
		StartPage: 1,
		Pages:     3,
		Limit:     4,
		Domain:    "com",
		Locale:    "en",
	},
)
```

### Configurable Options

For consistency and ease of use, this SDK provides a list of pre-defined commonly used parameter values as constants in our library. You can use them by importing the oxylabs package.

```go
import (
	"github.com/oxylabs/oxylabs-sdk-go/oxylabs"
)
```

Currently these are available for the `Render` and`UserAgent` parameters. For the full list you can check `oxylabs/types.go`. You can send in these values as strings too.

These can be used as follows:

```go
res, err := c.ScrapeGoogleSearch(
	"adidas",
	&serp.GoogleSearchOpts{
		UserAgent: oxylabs.UA_DESKTOP_CHROME, // desktop_chrome
		Render:    oxylabs.HTML,              // html
		Domain:    oxylabs.DOMAIN_COM,        // com
	},
)
```

### Context Options for Google sources

You can send in context options relevant to `google` sources. Here's an example for Google Search scraping:

```go
res, err := c.ScrapeGoogleSearch(
	"adidas",
	&serp.GoogleSearchOpts{
		Parse: true,
		Context: []func(oxylabs.ContextOption){
			oxylabs.ResultsLanguage("en"),
			oxylabs.Filter(1),
			oxylabs.Tbm("isch"),
			oxylabs.LimitPerPage([]serp.PageLimit{{Page: 1, Limit: 1}, {Page: 2, Limit: 6}}),
		},
	},
)
```

### Parse instructions

SDK supports [custom parsing](https://developers.oxylabs.io/products/web-scraper-api/features/custom-parser?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877).
There are 2 ways to provide `parsing_instructions` `_fns`:

```go
package main

import (
	"fmt"

	"github.com/oxylabs/oxylabs-sdk-go/ecommerce"
	"github.com/oxylabs/oxylabs-sdk-go/oxylabs"
)

func main() {
	const username = "username"
	const password = "password"

	// Initialize the SERP push-pull client with your credentials.
	c := ecommerce.InitAsync(username, password)

	ch, err := c.ScrapeUniversalUrl(
		"https://example.com",
		&ecommerce.UniversalUrlOpts{
			Parse: true,
			ParseInstructions: &map[string]interface{}{
				"title": map[string]interface{}{
					// Providing `_fns` as a map[string]interface{}.
					"_fns": []map[string]interface{}{
						{
							"_fn":   oxylabs.Xpath,
							"_args": []string{"//h1/text()"},
						},
					},
				},
				"second_paragraph": map[string]interface{}{
					// Providing `_fns` as a `[]oxylabs.Fn`.
					"_fns": []oxylabs.Fn{
						{
							Name: oxylabs.Xpath,
							Args: []string{"/html/body/div/p[2]"},
						},
					},
				},
			},
		},
	)
	if err != nil {
		fmt.Println(err)
		return
	}
	res := <-ch
	fmt.Println(res)
}
```

## Integration Methods

### Realtime Integration

Realtime is a synchronous integration method. This means that upon sending your job submission request, **you will have to keep the connection open** until we successfully finish your job or return an error.

The **TTL** of Realtime connections is **150 seconds**. There may be rare cases where your connection times out before you receive a response from us, for example, if our system is under heavier-than-usual load or the job you submitted was extremely hard to complete:

### Push Pull(Polling) Integration <a id="push-pull"></a>

Push-Pull is an asynchronous integration method. This SDK implements this integration with a polling technique to poll the endpoint for results after a set interval of time.

Using it as straightforward as using the realtime integration. The only difference is that it will return a channel with the Response. Below is an example of this integration method:

```go
package main

import (
	"fmt"

	"github.com/oxylabs/oxylabs-sdk-go/oxylabs"
	"github.com/oxylabs/oxylabs-sdk-go/serp"
)

func main() {
	const username = "username"
	const password = "password"

	// Initialize the SERP push-pull client with your credentials.
	c := serp.InitAsync(username, password)

	ch, err := c.ScrapeGoogleAds(
		"adidas shoes",
		&serp.GoogleAdsOpts{
			UserAgent: oxylabs.UA_DESKTOP,
			Parse:     true,
		},
	)
	if err != nil {
		panic(err)
	}

	res := <-ch
	fmt.Printf("Results: %+v\n", res)
}
```

### Proxy Endpoint

This method is also synchronous (like Realtime), but instead of using our service via a RESTful interface, you **can use our endpoint like a proxy**. Use Proxy Endpoint if you've used proxies before and would just like to get unblocked content from us.

Since the parameters in this method are sent as as headers there are only a few parameters which this integration method accepts. You can find those parameters at
https://developers.oxylabs.io/products/web-scraper-api/integration-methods/proxy-endpoint?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877.

The proxy endpoint integration is very open ended allowing many different use cases. To cater this, the user is provided a pre-configured `http.Client` and they can use it as they deem fit:

```go
package main

import (
	"fmt"
	"io"

	"github.com/oxylabs/oxylabs-sdk-go/oxylabs"
	"github.com/oxylabs/oxylabs-sdk-go/proxy"
)

func main() {
	const username = "username"
	const password = "password"

	// Init returns an http client pre configured with the proxy settings.
	c, _ := proxy.Init(username, password)

	request, _ := proxy.NewRequest(
		"GET",
		"https://www.example.com",
		nil,
	)

	// Add relevant Headers.
	proxy.AddUserAgentHeader(request, oxylabs.UA_DESKTOP)
	proxy.AddRenderHeader(request, oxylabs.HTML)

	request.SetBasicAuth(username, password)
	response, _ := c.Do(request)

	resp, _ := io.ReadAll(response.Body)
	fmt.Println(string(resp))
}
```

## Practical use cases

| Use case | How the SDK fits |
| --- | --- |
| Search engine results at scale | A `google_search` source returns parsed SERP data without writing selectors |
| E-commerce product and pricing data | Dedicated parsers return structured JSON for supported targets |
| Collecting thousands of URLs | Push-Pull submits the batch and you collect results when they are ready |
| Adding Oxylabs to a Go service | Typed structs and explicit errors fit normal Go error handling |
| Pages that need a browser | Browser instructions drive rendering, clicks and scrolls before capture |
| Fields no parser covers | Custom parsing instructions describe the fields you want in the request itself |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Less code to own:** request handling, retries and result parsing live in the SDK instead of your service.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Open source, MIT licensed:** read it, fork it, or send a pull request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

## FAQ

### Which Oxylabs product does this SDK call?

[Web Scraper API](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877). The SDK wraps its Realtime, Push-Pull and Proxy Endpoint integration
methods; it does not cover the Oxylabs Web API, which uses a Bearer API key and its own endpoints.

### What credentials do I need?

An Oxylabs Web Scraper API username and password, created in the
[dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877). They are the same credentials you would send with Basic authentication to the
raw API.

### When should I use Realtime instead of Push-Pull?

Realtime holds the connection open and returns the result in the same response — simplest for a
handful of URLs. Push-Pull submits the job and lets you collect it later, which is what you want for
large batches or long-running jobs. Both are covered under [Integration Methods](#integration-methods-2).

### Do I have to write my own parsers?

Not for supported targets. Dedicated parsers return structured JSON directly, and custom parsing
instructions let you describe the fields you want for anything else.

### Where do I find every parameter?

In the [Web Scraper API documentation](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877). This README covers the SDK's own surface; the
documentation is the reference for what each source and parameter accepts.

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.

## Additional Resources

See the official [API Documentation](https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&groupid=877) for
details on each API's actual interface, which is implemented by this SDK.

## Contributing

See [CONTRIBUTING](CONTRIBUTING.md) for more information.

## Security

See [Security Issue
Notifications](CONTRIBUTING.md#security-issue-notifications) for more
information.

## License

This project is licensed under the [MIT License](LICENSE).

## About Oxylabs

Established in 2015, Oxylabs are a market-leading web intelligence collection platform, driven by the highest business, ethics, and compliance standards, enabling companies worldwide to unlock data-driven insights.

[![image](https://oxylabs.io/images/og-image.png)](https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxylabs-sdk-go&utm_campaign=banner&groupid=877)
