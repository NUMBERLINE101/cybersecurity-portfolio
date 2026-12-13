# Advent of Cyber 2026 – Day 7: Home (Page) Alone

## Overview

This exercise explores how websites work from three perspectives: the page displayed to a visitor, the code used to build it, and the network requests made by the browser to load it.

The interactive exercise uses the TBFC Holiday Gift Portal as an example. The supplied evidence covers HTML, CSS, DNS resolution and an HTTP request/response.

## 1. The website: TBFC Holiday Gift Portal

The portal presents itself as a holiday gift claim page and asks the visitor to provide a full name, department or team, systems and applications used, current system password, and security tools used by the team.

![TBFC Holiday Gift Portal and its information fields](screenshots/02-holiday-gift-portal.jpg)

The request for a current system password is a major warning sign. A legitimate HR gift or benefits process should not require an employee's existing system password. The form therefore demonstrates how a festive pretext can be used to solicit sensitive information.

## 2. Inspecting the HTML form

The code view shows the page's HTML structure, including the document declaration, page title, heading, form and input fields.

![HTML code view with annotations](screenshots/03-html-form-analysis.jpg)

The visible code identifies the form method as `POST`. The annotations explain that a POST request sends submitted form data to the server, unlike a GET request, which is commonly used to retrieve a page.

The password field is declared with `type="password"`, which masks typed characters in the browser. Masking the characters does not make it safe to submit a password to an untrusted site.

## 3. DNS lookup and HTTP request/response

The request view illustrates the browser resolving `tbfc-holiday-2026.thm` to `10.10.87.42`, then connecting to the server.

![DNS lookup and HTTP request/response view](screenshots/04-dns-and-http-request.jpg)

The captured request includes:

- Method and path: `GET /confirm`
- Host: `tbfc-holiday-2026.thm`
- User-Agent: `Mozilla/5.0`
- Accept: `text/html`

The response shown is `HTTP/1.1 200 OK`. This indicates that the server successfully returned a response for the request, it does not establish that the website itself is trustworthy.

## 4. HTML and CSS fundamentals

The exercise also presents a simple Wareville webpage built with HTML.

![Basic HTML webpage source](screenshots/05-basic-html-page.jpg)

The HTML includes a document type declaration, language attribute, page title, image, heading and paragraph. These elements provide the structure and content of the page.

A CSS example then adds presentation rules such as background colour, text alignment, font family, maximum width, margins and heading colour.

![The same webpage with CSS styling](screenshots/06-html-with-css.jpg)

The code editor view shows the HTML and CSS together in an editing environment.

![HTML and CSS in the code editor](screenshots/07-code-editor-view.jpg)

The final rendered page demonstrates the visual result of applying those styles.

![Rendered Wareville webpage](screenshots/08-rendered-wareville-page.jpg)

## Key lessons

- HTML defines the structure and content of a webpage.
- CSS controls its visual presentation.
- Forms collect user input, and their method affects how the browser submits that data.
- DNS translates a domain name into an IP address before the browser connects to the web server.
- HTTP requests and responses allow browsers and servers to communicate.
- A `200 OK` response means the request succeeded at the HTTP level; it is not a guarantee that a site is legitimate or safe.
- Never enter an existing account password into an unfamiliar website, even when the page uses a convincing holiday, HR or rewards theme.

## Evidence and scope

The screenshots in `screenshots/` are taken from the supplied exercise evidence. The DNS address and HTTP exchange are recorded as displayed in the exercise environment, they should not be treated as proof of a live public service or independently verified infrastructure.
