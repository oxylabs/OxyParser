

<h1 align="center">
        🤖 Oxy® Parser
    </h1>
    <p align="center">
        <p align="center">Parse HTMLs automatically by only describing the Pydantic model.
        <br>
    </p>

   [![Oxylabs promo code](https://github.com/oxylabs/OxyParser/blob/master/gitoxy.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=oxyparser&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxyparser&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxyparser&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxyparser&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
  

Oxy® Parser does the heavy lifting of parsing HTMLs for you. It uses Pydantic models to describe the structure of the HTML and then automatically parses the HTMLs into the Pydantic models.:
- Describe a Pydantic model of your expected HTML structure
- Pass the URL or HTML to Oxy® Parser together with the Pydantic model
- Oxy® Parser will parse the HTML and return the parsed data as Pydantic models
- Oxy® Parser will also cache the selectors for later re-use, so you don't need to call OpenAI's API every time you want to parse the same HTML

Supported cache backends:
- Memory
- File
- Redis

- [What is Oxy® Parser?](#what-is-oxy-parser)
- [Installation](#installation)
- [Supported LLMs](#supported-llms)
- [Usage](#usage)
- [Known Issues](#known-issues)
- [Contributing](#contributing)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is Oxy® Parser?

Oxy® Parser turns an HTML page into typed Python objects from a description of what you want, not
from selectors you write. You define a Pydantic model with the fields you need, hand it a URL or an
HTML string, and an LLM works out how to extract each field.

The part that makes it practical is the cache: once the selectors for a page are worked out, they
are stored and reused, so the same layout does not cost another LLM call on every run. Memory, file
and Redis backends are supported.

Any model supported by [LiteLLM](https://github.com/BerriAI/litellm) can do the extraction. Supplying
Oxylabs scraper credentials is optional — without them you fetch the HTML yourself and pass it in.

## See the flowchart for detailed view

![flowchart.png](resources/flowchart.png)

## Installation

```bash
pip install oxyparser
```

## Supported LLMs

This project uses [LiteLLM](https://github.com/BerriAI/litellm) please refer to the documentation
to see the supported LLMs: https://docs.litellm.ai/docs/providers


## Usage

You will need to setup an `.env` file with the following variables:

`LLM_API_KEY`: Can be either OpenAI key, Claude key or any other LLM provider key. (See LiteLLM docs above for full info on supported LLMs)

`LLM_MODEL`: The model you want to use. (See LiteLLM docs above for full info on supported LLMs)

Scraper keys: they're optional, but if not provided, you will need to scrape and pass the HTMLs to Oxy® Parser yourself.
However, we highly suggest to use Oxylabs scraper since it will remove the hassle of getting HTMLs and will also
provide you with a lot of other benefits like rotating IPs, handling captchas, bypassing blocks.

Click here to sign up: https://dashboard.oxylabs.io/en/registration?productToBuy=SCRAPI_WEB&utm_source=github&utm_medium=referral&utm_content=oxyparser&groupid=877

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

`OXYLABS_SCRAPER_USER`: Your Oxylabs scraper user (optional)
`OXYLABS_SCRAPER_PASSWORD`: Your Oxylabs scraper password (optional)

```env
LLM_API_KEY=your_openai_api_key
LLM_MODEL=gpt-3.5-turbo
OXYLABS_SCRAPER_USER=your_oxylabs_scraper_user  # optional
OXYLABS_SCRAPER_PASSWORD=your_oxylabs_scraper_pass  # optional
```

Then you can use the following code to parse the website into structured data:

For full examples see the `examples` directory.

```python
import random
from pydantic import BaseModel
from oxyparser.oxyparser import OxyParser

class JobItem(BaseModel):
    title: str
    recruiter_name: str
    location: str
    description: str


# this page might expire
# if it does, please replace it with a new one
# https://career.oxylabs.io
# also if you're a python dev and looking for job, hit us up!
URL: str = "https://career.oxylabs.io/job/4c00bf2b/mid-python-developer/"
URL2: str = "https://career.oxylabs.io/job/efccbff6/senior-python-developer/"
URL_CHOICE = random.choice([URL, URL2])


async def main() -> None:
    parser = OxyParser()
    job_item = await parser.parse(URL_CHOICE, JobItem)
    print(job_item)


if __name__ == "__main__":
    import asyncio

    asyncio.run(main())
```


If you have a HTML string instead of a URL, you can pass it to the parser as well like so:

```python
parser = OxyParser()

html = "<html><body>" "<h1>John</h1>" "<h2>Smith</h2>" "<p>Svitrigailos st.</p>" "<span>2 years old</span></body></html>"
url = "https://example.com"  # url is needed to cache selectors
parsed_item = await parser.parse(url=url, model=JobItem, html=html)
print(job_item)
```

## Practical use cases

| Use case | How Oxy® Parser fits |
| --- | --- |
| Layouts that change often | Describe the fields once; re-derive selectors instead of rewriting them |
| Many sites, one output shape | One Pydantic model, applied to pages that are structured differently |
| Prototyping an extractor | Go from a model definition to typed data without writing XPath |
| Keeping the LLM bill down | Cached selectors mean repeat runs of the same layout need no new call |
| Parsing HTML you already have | Pass an HTML string instead of a URL; the URL is only a cache key |
| Pages that block plain requests | Add Oxylabs scraper credentials and fetching, rotation and blocks are handled for you |

## Why choose Oxylabs?

- **No selectors to maintain:** the model description is the contract, not an XPath you wrote last quarter.
- **Cached by design:** selectors are reused, so repeat parses do not pay for repeat LLM calls.
- **Your choice of model:** anything LiteLLM supports, with your own key.
- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/scraper-api/web/pricing?utm_source=github&utm_medium=referral&utm_content=OxyParser&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

## FAQ

### Do I need an Oxylabs account to use it?

No. The Oxylabs scraper credentials are optional — without them, you fetch the HTML yourself and pass
it to the parser. With them, retrieving the page, rotating IPs and handling blocks is done for you.

### Which LLMs are supported?

Whatever LiteLLM supports. You set `LLM_API_KEY` and `LLM_MODEL` in a `.env` file; see the
[LiteLLM provider list](https://docs.litellm.ai/docs/providers).

### Does every parse call the LLM?

No. Selectors are cached after the first successful parse of a layout and reused afterwards. Memory,
file and Redis cache backends are available.

### What if a field extracts incorrectly?

It happens with very long or deeply nested values — a long description is the usual case. The
practical fix today is editing the cached selector by hand; see [Known Issues](#known-issues).

### Can I parse HTML I already have?

Yes. Pass `html=` along with a URL, which is used only as the cache key. There is an example under
[Usage](#usage).

## Learn more

- [Web Scraper API documentation](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=OxyParser&groupid=877) — the scraper behind the optional credentials.
- [Web Scraper API pricing](https://oxylabs.io/products/scraper-api/web/pricing?utm_source=github&utm_medium=referral&utm_content=OxyParser&groupid=877)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=OxyParser&groupid=877)

Related repositories: [Python SDK](https://github.com/oxylabs/oxylabs-sdk-python), [Quick Start Guide](https://github.com/oxylabs/quick-start-guide), [Web Scraper API Scheduler](https://github.com/oxylabs/Oxylabs-Web-Scraper-API-Scheduler)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=OxyParser&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.

## Known Issues

There are know nuances where sometimes the extracted xpath fails to extract some data. 
For example where description is very long or nested by many elements. In such cases for now we recommend manually
editing the selectors in cache. These shouldn't be an often case though.
Create an issue if you encounter any other issues.

## Contributing

We welcome all contributions. To contribute - clone the repo, create a new branch, make your changes and create a pull request.
