Welcome to the 13F wiki!

{There has to be an easier way! Well, at least since the SEC adopted the XML format. Python pandas can help. Here's a module to scrape 13F: https://github.com/rsvp/fecon235/blob/master/nb/yi_secform.py 

A demonstrative IPython notebook can be viewed here: https://github.com/rsvp/fecon235/blob/master/nb/SEC-13F-parse.ipynb which does some needed sorting on a portfolio. 

More computational data tools for economics in development at **fecon235** https://github.com/rsvp/fecon235}


That does look like a good way to pull the 13F data into pandas and from dump to Postgres. But the difficult part isn't pulling data from the xml its getting the accession numbers and generating the urls without looking them up through xpath scraping. In From13FUpdater.py it's roughly 20 lines of code for pulling, cleaning and storing the actual 13F in the database, but the majority of the work is getting the location of the form and then looking up tickers from the cusips. 