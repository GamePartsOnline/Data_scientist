Introduction
In this project, you will manipulate arrays and hashes containing hundreds of elements through a well-organized Ruby program. It serves as an excellent introduction to more advanced and creative projects you’ll encounter next week. You’ll start by creating a Ruby folder and preparing the first program. Then, you’ll receive a list of journalists to perform operations on. Finally, you’ll be given two lists to transform into a large hash that you’ll later manipulate.

The project

2.1. A folder
Create a GitHub repository with the following structure:

text
your_folder
├── lib
│   ├── 00_journalists.rb
│   └── 01_cryptocurrencies.rb
└── README.md
2.2. Big data
With your group, you’ve heard about a thriving concept called Big Data. You’ve decided to dive in and offer consulting services at outrageous rates. Thanks to your impressive skills in building landing pages, you already have your first client: a Growth Hacking company. They’ve obtained a list of several hundred Twitter accounts they want analyzed.

From this array, write a Ruby program that answers the following questions:

How many handles are there in the array?

What is the shortest handle in the list?

How many handles contain 5 characters (the “@” does not count)?

How many handles start with a capital letter (the first letter right after “@”)?

Sort the handle list alphabetically.

Sort the handle list by length (shortest first, then longest).

What is the position in the array of the handle "@epenser"?

Display a distribution of handles by their length (number of handles with 1 character, 2 characters, 3 characters, etc.).

When the script runs, the answers should appear in your terminal using puts. You can make the program livelier by adding comments, jokes, or even creating a menu that lets the user choose which question to answer.

2.3. Blockchain
After your firm’s success, you decided to combine even more buzzwords by doing big data on blockchain. Your innovative idea is disrupting consulting, and major corporations seeking digital transformation are eager to hire you. You’ve just signed a contract with Carrefour.io and will analyze cryptocurrency data.

You’ll now work with hashes. Here are two arrays — one containing currency names, and another containing prices.
Associate each currency with its amount to create a hash like:

ruby
my_hash = { Bitcoin: 6558.07, Ethereum: 468.95, XRP: 0.487526, ... }
Hint: You can create the hash manually with a loop, but consider whether Ruby offers a method for this purpose.

Once the association is done, write a Ruby program that provides:

The cryptocurrency (or cryptocurrencies) with the highest value.

The cryptocurrency (or cryptocurrencies) with the lowest value.

The currencies with a value below 6000.

The most expensive currency among those below 6000.

Expected deliverable
Your deliverable should be a GitHub repository following the structure described in 2.1.
Each program must allow reviewers to obtain answers to all listed questions.