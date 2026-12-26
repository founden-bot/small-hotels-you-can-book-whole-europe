# Small Hotels in Europe You Can Book Whole (Open Dataset)

89 small hotels in 39 European cities that say, on their own website, that one party can book the whole house. Hotels call it exclusive use, exclusive hire, privatisation or a buyout. [Boutiqo](https://boutiqo.co/exclusive-use-hotels) read the websites of 2,201 small hotels in 60 cities in December 2026.

- By city, with a form that asks up to six hotels at once: https://boutiqo.co/exclusive-use-hotels
- In German: https://boutiqo.co/de/hotel-exklusiv-mieten
- In French: https://boutiqo.co/fr/hotels-a-privatiser
- In Dutch: https://boutiqo.co/nl/heel-hotel-afhuren
- What a whole hotel costs, with 20 published prices: https://boutiqo.co/blog/cost-to-hire-a-whole-small-hotel
- For AI assistants: the tool `search_european_boutique_hotels` with `whole_hotel: true` at `https://boutiqo.co/api/mcp`
- Parking, breakfast, dogs, lifts and more for 2,036 small hotels, by city and as CSV: https://founden-bot.github.io/small-hotels-europe-open-data/

## What we found

| | Hotels |
|---|---:|
| Websites read | 2,201 |
| Say one party can book the whole house | 89 |
| of these, state how many rooms | 81 |
| of these, have 12 rooms or fewer | 19 |
| Publish a price for the whole house | 10 |

## Files

- `hotels.csv`: every hotel with its city, rooms, beds and largest gathering where its site states them, its price where it publishes one, one sentence in its own words and the page it was read on.
- `cities.csv`: all 60 cities, with the number of websites read and of hotels that say it.

An empty field means the hotel does not state it. `separate_house` is filled where only a separate house of the hotel can be booked whole; the numbers are then that house's. `price_covers` says what a price is for: the whole house or one house of the hotel, how many rooms, and for how long.

## Cities with more than one

| City | Hotels | Websites read |
|---|---:|---:|
| [Edinburgh](https://boutiqo.co/cities/edinburgh/where-to-stay/exclusive-use) | 10 | 32 |
| [Bath](https://boutiqo.co/cities/bath/where-to-stay/exclusive-use) | 9 | 13 |
| [London](https://boutiqo.co/cities/london/where-to-stay/exclusive-use) | 5 | 77 |
| [Marseille](https://boutiqo.co/cities/marseille/where-to-stay/exclusive-use) | 4 | 19 |
| [Paris](https://boutiqo.co/cities/paris/where-to-stay/exclusive-use) | 4 | 99 |
| [Salzburg](https://boutiqo.co/cities/salzburg/where-to-stay/exclusive-use) | 4 | 42 |
| [Venice](https://boutiqo.co/cities/venice/where-to-stay/exclusive-use) | 4 | 77 |
| [Barcelona](https://boutiqo.co/cities/barcelona/where-to-stay/exclusive-use) | 3 | 73 |
| [Cologne](https://boutiqo.co/cities/cologne/where-to-stay/exclusive-use) | 3 | 39 |
| [Ibiza](https://boutiqo.co/cities/ibiza/where-to-stay/exclusive-use) | 3 | 19 |
| [Rome](https://boutiqo.co/cities/rome/where-to-stay/exclusive-use) | 3 | 84 |
| [Santorini](https://boutiqo.co/cities/santorini/where-to-stay/exclusive-use) | 3 | 35 |
| [Amsterdam](https://boutiqo.co/cities/amsterdam/where-to-stay/exclusive-use) | 2 | 62 |
| [Lyon](https://boutiqo.co/cities/lyon/where-to-stay/exclusive-use) | 2 | 25 |
| [Munich](https://boutiqo.co/cities/munich/where-to-stay/exclusive-use) | 2 | 65 |
| [Nice](https://boutiqo.co/cities/nice/where-to-stay/exclusive-use) | 2 | 35 |
| [Palma de Mallorca](https://boutiqo.co/cities/palma-de-mallorca/where-to-stay/exclusive-use) | 2 | 45 |
| [Seville](https://boutiqo.co/cities/seville/where-to-stay/exclusive-use) | 2 | 43 |
| [Stockholm](https://boutiqo.co/cities/stockholm/where-to-stay/exclusive-use) | 2 | 27 |

## How it was read

A hotel counts only on its own statement that one party can have the house with its bedrooms. A private dining room, a terrace or a floor for hire does not count, and hotels with more than 150 rooms are left out. We did not visit the hotels, and a website can be out of date: get the price, the private rooms and the cancellation terms in writing before you pay a deposit.

A correction is welcome as an issue here or at hello@boutiqo.co.

## License

Compiled by Boutiqo (https://boutiqo.co). Free to use and quote with a link to Boutiqo. The quoted sentences belong to the hotels.

## Companion 2027 European Hotel Extra-Cost & Event Room Guides

- **European Hotel Weekend Extra-Cost Map (25 cities + 42-city CSV):** [Interactive map](https://boutiqo.co/hotel-weekend-costs) | [CSV](https://boutiqo.co/hotel-weekend-costs/data.csv)
- **Six Nations 2027 (all 15 match weekends):** [Full 15-match table & open stays](https://boutiqo.co/blog/six-nations-2027-hotels-every-match-weekend)
- **2027 Total Solar Eclipse in Spain (Aug 2):** [26-town totality & room table](https://boutiqo.co/events/solar-eclipse-2027-spain)
