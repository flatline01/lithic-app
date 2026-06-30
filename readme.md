# For all the Fish

## A short explanation of how you found the hidden challenge

First step is usually to pop open the dev tools and check the terminal. There may be messages printed to the log with more instructions. Since this was a Greenhouse hosted app, the chances were low, as they generally wouldn't allow arbitrary JS to run. From there, checked for any hidden elements, as the page was styled. Nothing obvious popped out, except for the "random" links. One stood out with a long string. This could be a gtm (or similar) tracking link, but it was suspiciously long, and not a true link. Copied the string, popped it in a base64 decoder, and done.

## How you decoded the original string

Copy&pasted into a decoder app. Copy&pasting base64 into a terminal could contain malicious commands. A web based tool is much safer.

## What this script does

* Check for env
* set up a parser for the CLI
    * check for required named args
    * return help message if missing
* decrypt the password
    * use password and _key
    * XOR cipher, zip the first two pairs, decode the result back to text
* generate the proof
    * use candidate name passed in as a CLI arg and the result from the decrypt
    * normalize the name by stripping out whitespace and casting it to lowercase
    * make sure the normalized name isn't blank
    * hash `name` + `the answer to life the universe and everything` + `the last message from the dolphins` with a sha256 hashing function
    * print the output to the console
    * assert the result

## The command you ran

* docker cp /puzzle.py python-container:/app/
* docker exec -it python-container /bin/bash
* cd app
* DONT_PANIC=1 python3 puzzle.py --candidate "Joseph Porto"

## The exact output you received
Decrypted password: 42
Candidate: Joseph Porto
Proof code: c64d60a4390b

## The final decrypted answer

42 - the answer, but not the question. Full decoded base64 challenge is in the repo as `decoded.md`.

## Any tools you used, including AI tools

Docker, VSCode, web devtools, [base64decode](https://www.base64decode.org/), Google AI for the exact XOR/zip explaination