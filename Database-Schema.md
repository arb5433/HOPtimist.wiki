![Database Schema](https://github.com/arb5433/HOPtimist/blob/6c772592b2a9ba6f2af0369adf750b2ae83f4caa/wiki-resources/hoptimist-schema.png)

***


# Tables

## `users`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
username | string | not null, unique
email | string | not null, unique
hashedPassword | string | not null
created_at | timestamp | not null
updated_at | timestamp | not null

## `countries`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
name | string | not null
created_at | timestamp | not null
updated_at | timestamp| not null

## `breweryTypes`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
type | string | not null
created_at | timestamp | not null
updated_at | timestamp| not null

## `beerStyles`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
style | string | not null
created_at | timestamp | not null
updated_at | timestamp| not null

## `breweries`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
name | string | not null
countryId | int | not null
typeId | int | not null
created_at | timestamp | not null
updated_at | timestamp| not null

* `countryId` references the `countries` table
* `typeId` references the `breweryTypes` table

## `beers`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
name | string | not null
breweryId | int | not null
abv | int | 
ibu | string | 
styleId | int | not null
description | string | 
created_at | timestamp | not null
updated_at | timestamp| not null

* `breweryId` references the `breweries` table
* `styleId` references the `beerStyles` table

## `wishlist`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
userId | int | not null
beerId | int | not null
created_at | timestamp | not null
updated_at | timestamp| not null

* `userId` references the `users` table
* `beerId` references the `beers` table

## `reviews`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
userId | int | not null
beerId | int | not null
review | text | 
rating | int | not null
imageUrl | string | 
created_at | timestamp | not null
updated_at | timestamp| not null

* `userId` references the `users` table
* `beerId` references the `beers` table