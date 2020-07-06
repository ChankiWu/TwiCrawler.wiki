# Synopsis

**geo-tag is a module to tag each tweet json a geo-information.**
The geo-information includes its stateID, stateName, countyID, countyName, cityID, cityName, coordinate(longitude, latitude), and source which it is used to infer. (We currently only consider the U.S. domestic field.)

# Motivation
[Cloudberry](https://github.com/ISG-ICS/cloudberry) and other clients need the geo-informaton in the tweets to implement some corresponding functions.

# Implementation Idea
To infer each tweet releted geo-information, we take strategy as follow:
+ Extract coordinate information with two steps. First step is to check `coordinates` field and get it. Additionally, we mark the`coordinate_source` to `coordniates`. If it is none, we take the second step which is to check `coordinates` from `bounding_box` field and pick a random point from the polygon(rectangle). Furthermore, we mark the`coordinate_source` to `bounding_box`. Besides, there are three modes you could choose and the default one is UNIFORM_DISTRIBUTION_RANDOM.

+ To infer the city, county and state information, we first check the `place` field in the tweet to get the full cityName and infer other information from `city.json`, so the `source` is `place`.

+ If `place` field is none, we continue to check if we have coordinates. If so, we use STRTREE and `bounding_box` to infer the location depend on the longitude and latitude. Hence, the  `source` is `coordinate`.

+ If we do not have coordinate, we would continue to check `location` field in the `user` field, and also infer other information including inferred coordinate from `city.json`, so the  `source` is `user` and `coordinate_source` is `user_location`.

# Usage

## Introduction
We have a class named `TwitterJSONTagger` and `tag_one_tweet` is a function interface for you to use this module. We take a tweet(json format) as input parameter. Furthermore, to use our function, just simply call `tagged_tweet = twitter_json_tagger.tag_one_tweet(tweet_data)` and `twitter_json_tagger` is an object of the class. It will return you a tweet json(dictionary) includes a key-value pair called `geo_tag`.

Besides, we have three modes to randomly pick a point from area polygon of city. We have three enum types which are `GEO_CENTER`, `UNIFORM_DISTRIBUTION_RANDOM`, `NORMAL_DISTRIBUTION_RANDOM`. You could pass the type you want as parameter of initialize `TwitterJSONTagger` class and the default one is `UNIFORM_DISTRIBUTION_RANDOM`. For example, the input is `twitter_json_tagger = TwitterJSONTagger(random_mode=RandomMode.GEO_CENTER)`, and the expected output should be `defaultdict(<class 'int'>, {'tweet': 25729, 'geo_tag': 778, 'place': 50, 'coordinate': 1})
average performance for 100 tweets:  0.024080888326848234 s`. (We use a Twitter dataset which includes 25729 tweets to test.) Note, when you choose the other two random modes, the result may be different due to the randomness. 

## Requirement
+ Python version: 3.6
+ Required packages: [pygeoj](https://pypi.org/project/PyGeoj/ "pygeoj"), [shapely](https://pypi.org/project/Shapely/ "shapely"). (Please refer to `requirements.txt` for more information)
+ Prepared json file: `city.json`, `us_state_abbrev.json`.

## How to run
Run command in terminal `python geo_tag.py` under the directory `geo_tag` folder.

# Performance
![](https://i.ibb.co/8rj5N20/image.png)
