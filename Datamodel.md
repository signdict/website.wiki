# Data Model

## Word

* Language
* Text
* Description 
* has_many :videos
* has_many :tags
* Somehow links to words in other languages or even in the same for synonyms

One little note: it is possible to have more than one video per word. The german sign
language has lots of variations and dialects, there is no "rigt" sign, just many possible
ones. I am thinking of adding a voting functionality to upvote the most common used or
something like that.


## Video

* User
* State (uploaded, transcoded, waiting_for_review, published, deleted)
* Copyright
* license
* Link to original
* has_many :votes
* type (at first only word, but later also: phrases, lesson, ...)

## User

* Email
* Name
* Short Bio
* Picture
* has_many :videos
* has_many :votes_on_videos

## Language

* Letter Code (ISO 639-3) for Sign Language
* Long Name
* Short Name
* Default i18n language for site

For example: gsg, "Deutsche Gebärdensprache", "DGS", "de"
