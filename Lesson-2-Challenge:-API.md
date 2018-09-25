I decided to scrape these pages: 

https://www.huffingtonpost.com/entry/donald-trump-deborah-ramirez_us_5baa5c90e4b0f101d3832b87
https://www.huffingtonpost.com/entry/republicans-hire-woman-question-kavanaugh-blasey-ford_us_5baa7220e4b0f101d3836602
https://www.huffingtonpost.com/entry/bill-cosby-sexually-violent-predator-sentencing_us_5ba6c3dbe4b069d5f9d37fc4
https://www.huffingtonpost.com/entry/andrea-constand-impact-statement-bill-cosby_us_5baa52eee4b0f101d3831026
https://www.huffingtonpost.com/entry/beto-orourke-defends-senate-rival-ted-cruz-after-restaurant-heckling-incident_us_5baa48b1e4b07dc0b87e1ee9
https://www.huffingtonpost.com/entry/kavanaugh-yale-roommate-drunk_us_5baa0c62e4b0375f8fa04108
https://www.huffingtonpost.com/entry/murkowski-kavanaugh-confirmation_us_5baa5d98e4b07dc0b87e5482

As of this writing, these are the top articles on Huffington post at least shown here in Los Angeles, CA.

I am going to grab the links and examine whether they are internal or external, references or shares.  I would expect most of the external links to be shares and most of the links to be internal, since huffpost wants to keep users on its site.

It would be interesting to see how much of an echo chamber huffpost is, based on how many external references it gives and the types of references that it gives.  A fuller analysis would need to compare different news sites so we can get a sense of how huffpost fares against other sites.

The first part is to grab the data.

# Data Collection
```python
import scrapy
from scrapy.crawler import CrawlerProcess

oo = list()

class huff(scrapy.Spider):
    name = "HP"
    
    # Here is where we insert our API call.
    start_urls = [
        'https://www.huffingtonpost.com/entry/donald-trump-deborah-ramirez_us_5baa5c90e4b0f101d3832b87',
        'https://www.huffingtonpost.com/entry/republicans-hire-woman-question-kavanaugh-blasey-ford_us_5baa7220e4b0f101d3836602',
        'https://www.huffingtonpost.com/entry/bill-cosby-sexually-violent-predator-sentencing_us_5ba6c3dbe4b069d5f9d37fc4',
        'https://www.huffingtonpost.com/entry/andrea-constand-impact-statement-bill-cosby_us_5baa52eee4b0f101d3831026',
        'https://www.huffingtonpost.com/entry/beto-orourke-defends-senate-rival-ted-cruz-after-restaurant-heckling-incident_us_5baa48b1e4b07dc0b87e1ee9',
        'https://www.huffingtonpost.com/entry/kavanaugh-yale-roommate-drunk_us_5baa0c62e4b0375f8fa04108',
        'https://www.huffingtonpost.com/entry/murkowski-kavanaugh-confirmation_us_5baa5d98e4b07dc0b87e5482'
        ]

    # Identifying the information we want from the query response and extracting it using xpath.
    def parse(self, response):
        links = response.xpath('//a')
        for i, link in enumerate(links):
            ref = link.xpath('@href').extract()
            if (ref != '') & (ref != None) & (ref != '/'):
                oo.append(ref)
        #f = open("webmd.txt","w+")
        #    for i in range(len(links)):
        #        f.write("This is line %d\r\n" % (i+1))
        #f.close()    
    
process = CrawlerProcess({
    'FEED_FORMAT': 'json',
    'FEED_URI': 'PythonLinks.json',
    # Note that because we are doing API queries, the robots.txt file doesn't apply to us.
    'ROBOTSTXT_OBEY': True,
    'USER_AGENT': 'ThinkfulDataScienceBootcampCrawler (thinkful.com)',
    'AUTOTHROTTLE_ENABLED': True,
    'HTTPCACHE_ENABLED': True,
    'LOG_ENABLED': False,
    # We use CLOSESPIDER_PAGECOUNT to limit our scraper to the first 100 links.    
    'CLOSESPIDER_PAGECOUNT' : 10
})

# Starting the crawler with our spider.
process.crawl(huff)
process.start()
```

Rather than saving to a file, it is easier to save to a list.  I show the code for the file here, to show that I can do it.

We end up with 826 links.

The next step is to clean and sort them as some of them are emails, and some are merely images, or run some kind of javascript.

# Feature Creation
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

df = pd.DataFrame(oo, columns=['url'])

df = df[(df['url'] != '/') & (df['url'] != '#') & ('mailto' not in df['url'])]
df.dropna(inplace=True)

def clean(row):
    if row[0] == '/':
        row = row[1:]
    return row.replace('https://', '').replace('http://', '').replace('javascript:void(0)', '')
    
df['url'] = df['url'].apply(lambda x: clean(x))
df = df[df['url'] != '']
df['com'] = df['url'].apply(lambda x: x.split('/'))

#Here I want to split internal and external links.  Since huffington post sometimes links to itself with the full url, sometimes without SSL and sometimes as a relational url, we need a function to sort them out.  There are some links to other language versions of huffington post, but I include those since they are all maintained by the company and contain the string 'huff'
def hp(row):
    if ('.' in row[0]):
        if ('huff' in row[0]):
            return True
        else:
            return False
    else:
        return True
    return False
    
df2 = df
df2['hp'] = df2['com'].apply(lambda x: hp(x))

#Here I identify where external links go to by domain.  't.co' is sometimes the shortlink for twitter, so I include that here.
def wherein(url):
    urls = url[0].split('.')
    if (len(urls) == 2):
        if (urls[0] == 't'):
            return 'twitter'
        return urls[0]
    else:
        return urls[1]

websites = list()
for i in range(len(nothp)):
    websites.append(wherein(nothp.iloc[i]))

from collections import Counter 
fromWhere = Counter(websites)
#just curious
#result: Counter({'twitter': 36, 'oath': 35, 'facebook': 22, 'tlnk': 14, 'instagram': 7, 'aol': 7, 't': 3, 'rainn': 3, 'nytimes': 2, 'newyorker': 2, 'nsvrc': 2, 'politico': 1, 'philly': 1, 'abc7news': 1})

df2['not'] = df2[df2['hp'] == False]['com'].apply(lambda x: wherein(x))

#I can get more refined by here is a rough categorization by types of internal links:
df2['author'] = df2[df2['hp'] == True]['com'].apply(lambda x: True if x[0] == 'author' else False)
df2['topic'] = df2[df2['hp'] == True]['com'].apply(lambda x: True if x[0] == 'topic' else False)
df2['section'] = df2[df2['hp'] == True]['com'].apply(lambda x: True if x[0] == 'section' else False)

#I need to fill in all the NaNs
df2.fillna(False)

# Data Analysis

![](https://github.com/alexanderlee08/data-science-unit-5/blob/master/download-22.png)

As expected, most of the links are internal.

Since this is a news site, lets see the types of links it gives.

![](https://github.com/alexanderlee08/data-science-unit-5/blob/master/download-23.png)

The vast majority of the links are related to other feature stories.  

What about the external links?

![](https://github.com/alexanderlee08/data-science-unit-5/blob/master/download-24.png)

Surprisingly the references and share links are the same!  Does huffpost favor one type of sharing over another?

From the counter, seen previously it looks like twitter is by far the most present.

![](https://github.com/alexanderlee08/data-science-unit-5/blob/master/download-25.png)

No surprise then that twitter has the most links.  

I had started off assuming that most of the links would be to share the stories out.  This is not the case.  Instagram has the smallest presence.  We know that there is an instagram share on every page and since there are 7 pages, instagram's 7 links are the baseline of what is shared.  We can then assume that most of the news is external links to twitter and facebook.  By far, twitter has the most news, supporting the reputation twitter has as a generator of social meaning.

This concludes my examination.  Huffpost favors its own sources for news, and links to itself by far.  Its emphasis is on feature stories, although its regular sections and authors have some consideration.  Huffpost is tied to media so it ties itself strongly to twitter, which makes sense because twitter allows strangers to interact.  Facebook is more for people who are already in your network, so while its news is relevant it has less content for us to examine.
