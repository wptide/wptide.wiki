[[images/logo.png]]

## Vision
Inspired by the proverb _“A rising tide lifts all boats”_, when we lower the barrier of entry to writing and choosing quality code for enough people, it will lift the quality of code across the whole WordPress ecosystem. Tide’s vision is to make it easy to improve the quality of code throughout the WordPress ecosystem and help WordPress site owners make better choices about plugins and themes.

## Goals

## Overview
Tide services are responsible for the following:
* The Sync Server polls the WordPress.org API's for themes and plugins to process and writes them to a queue.
* The PHPCS Server reads messages from a queue and runs reports against both plugins and themes, then sends the results back to the Tide API.
* The Lighthouse Server reads messages from a queue and runs Google Lighthouse reports against the themes only, then sends the results back to the Tide API.

## Getting started
For details on setting up Tide, please read through the instructions in our [README](https://github.com/wptide/wptide/blob/develop/README.md).

## Questions or need help?
Check out the [Contact Us](https://github.com/wptide/wptide/blob/develop/README.md#contact-us) section in our README for different ways of getting in touch. Be sure to read the [CONTRIBUTING](https://github.com/wptide/wptide/blob/develop/CONTRIBUTING.md) guidelines before reporting a new Tide issue or opening a pull request.