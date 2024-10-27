# Project 3. Evolutions of databases' associated key words

## Research Aim : 
Leverage key words associated to each database publication to understand the trends in databases contents and topic over time.

## Research questions: 

1. What are the 5 most common key-words associated to old databases (published more than 20 years ago), databases published 20 to 10 years ago, and recent databases (published in the last 10 years)?

**Hypothesis** : The key-words associated with databases over time are random

**Methods** : Compare top five key-words associated with old databases vs top 5 key-words associated with recent databases

**Potential visualizations**: Table or just as text

2. When are the first databases using "DNA", "COVID" and "Protein" published and what is the evolution over time of this key word?

**Hypothesis** : The most recent key-words are "COVID' and "Protein: and they became more popular throughout time. 

**Methods** : Compare number of databases that contain "COVID" or "Protein" or "DNA"

**Potential visualizations**: Bar chart or area plot

3. What is the proportion available vs unavailable databases using "Human", "Mice" and "Bacteria" as key-word?

**Hypothesis** : There will be more unavailable than available databases using "Human", "Mice" and "Bacteria" as key-word

**Methods** : Compare number of unavailable to available databases

**Potential visualizations**: Bar chart or pie chart

## Dataset description:

111989 entries (1 entry per database and keywords), each database can have several entries according to the number of keywords associated with that database. Additionally, in tab 2, the complete list of keywords included is available. Excluded the Databases never online.


## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- first_publication : Date of the first article publication of the database
- available : TRUE if the database is available online in 2024, FALSE if not
- Keywords : Keyword associated to the database
