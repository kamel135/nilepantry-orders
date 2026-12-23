# NilePantry Orders - Sprint 1: Network & API Landscape

**Live Order-Status Page (GitHub Pages):** https://kamel135.github.io/nilepantry-orders/web/order-status/

This repository contains the Sprint 1 deliverables for the NilePantry online grocery platform: the network & API landscape diagram, real `nslookup`/`curl` and Wireshark traffic captures against public stand-in services, an automated Postman API exploration collection, a responsive and accessible static order-status page for order `NP-MAA-29874`, and the full landscape report.

## Repository Structure

    nilepantry-orders/
    |-- README.md                                            # Project overview, live link, and usage instructions
    |-- .gitignore                                           # Ignored OS, editor, and temporary files
    |-- web/
    |   \-- order-status/
    |       |-- index.html                                   # Semantic, accessible static HTML5 order-status page
    |       \-- styles.css                                   # Mobile-first responsive CSS3 (1 col -> 2 cols at 768px)
    |-- postman/
    |   \-- nilepantry-api-exploration.postman_collection.json # Postman v2.1 collection (9 requests, 18 passing tests)
    |-- network/
    |   |-- landscape-diagram.png                            # Architecture diagram (protocols, ports, TCP/IP & TLS)
    |   |-- curl/
    |   |   |-- 01-dns-lookup.txt                            # nslookup A & AAAA records for jsonplaceholder.typicode.com
    |   |   |-- 02-timing.txt                                # curl -w timing breakdown (DNS, TCP, TLS, TTFB, total)
    |   |   |-- 03-get-customer.txt                          # Verbose GET /users/1 (-v)
    |   |   |-- 04-head.txt                                  # HEAD /users/1 (-I)
    |   |   |-- 05-post-task.txt                             # POST /todos with JSON body (201 Created)
    |   |   |-- 06-not-found.txt                             # GET /todos/9999 (404 Not Found)
    |   |   \-- 07-plain-http.txt                            # Plain HTTP GET http://example.com (-v)
    |   \-- wireshark/
    |       |-- https-to-api.pcapng                          # Filtered capture: DNS, TCP handshake, TLS Client Hello
    |       \-- plain-http.pcapng                            # Filtered capture: readable HTTP GET & 200 OK
    \-- docs/
        \-- landscape_report.pdf                             # Full Sprint 1 report (<= 8 pages) with screenshots

## How to Run / View Locally

1. **Order-Status Page:**
   Open the live GitHub Pages link above, or serve it locally:

       cd web/order-status
       python3 -m http.server 8000

   Then open `http://localhost:8000` in your browser.

2. **Postman Collection:**
   Open Postman -> Import -> select `postman/nilepantry-api-exploration.postman_collection.json` -> click **Run collection** in Collection Runner (uses the collection variable `baseUrl = https://jsonplaceholder.typicode.com`).

3. **Wireshark Captures:**
   Open `network/wireshark/https-to-api.pcapng` and `network/wireshark/plain-http.pcapng` directly in Wireshark.

4. **HTML Validation Note:**
   The online W3C HTML Validator was offline during submission due to the 19-20 December 2026 W3C security incident (`https://status.w3.org/incidents/rldclvrkyfxb`). Local validation was verified with `npx html-validate web/order-status/index.html` (0 errors, 0 warnings).

## AI Assistance Disclosure

An AI assistant was used during this sprint to explain networking, REST, and WCAG accessibility concepts, review the hand-drawn architecture diagram and semantic HTML/CSS structure, and assist with structuring and formatting the final report and documentation. All commands, packet captures, Postman runs, diagram drawing, and live browser tests were executed and verified directly by the author.
