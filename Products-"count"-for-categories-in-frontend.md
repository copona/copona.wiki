Current code "counts" products for every categories in Frontend, if in admin it's configured to show the count.
This "count" selects cannot be cached, and in the scenario with many categories in menu and ~>500 products, the performance is very low.

Should be static value calculated on a time-basis and saved in database for every category, and reset cache if purchase is made or product added,expired.
