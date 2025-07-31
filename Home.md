# Roadmap

Welcome to the official roadmap for the MyDramaList Unofficial API. This document outlines the planned features and improvements to add more value for users and enhance the overall experience.

The roadmap is a living document and priorities may shift. Contributions and suggestions are always welcome!

---

## `Phase 1: Feature Expansion`

This phase focuses on adding new, highly requested features and endpoints to make the API more powerful and comprehensive.

### Pagination for List Endpoints
*   **Status:** `PLANNING 📝`
*   **Description:** Currently, endpoints that return lists (like `/search`, `/reviews`) only provide a single, limited page of results. This feature will introduce `page` and `limit` query parameters, allowing users to navigate through all available results programmatically.
*   **Implementation Details:**
    *   Add optional `page` and `limit` query parameters to the relevant FastAPI endpoints.
    *   Update scraper functions to handle these parameters by navigating to the correct pages on MyDramaList.
    *   Include pagination metadata in the API response (e.g., `currentPage`, `totalPages`, `totalResults`).
    *   **Example Usage:** `/api/search/q/alchemy?page=2&limit=20`

### Advanced Search & Filtering
*   **Status:** `PLANNING 📝`
*   **Description:** The current search is limited to a single keyword. An advanced search endpoint will provide powerful filtering capabilities, enabling users to find titles based on specific criteria like genre, country, year, and airing status.
*   **Implementation Details:**
    *   Create a new endpoint, tentatively `/api/search/advanced`.
    *   Accept query parameters for filters such as `genre`, `tags`, `country`, `year`, `status` ('Airing', 'Completed'), and `type` ('Drama', 'Movie').
    *   Build the logic in the scraper to construct the correct MyDramaList advanced search URL from these parameters.

### Expanding the API: New Endpoints
*   **Status:** `PLANNING 📝`
*   **Description:** To make the API more comprehensive, we plan to add several new endpoints that provide data currently unavailable.
*   **Planned Endpoints:**
    *   `GET /api/id/{slug}/recommendations`: Scrape the "Recommendations" page for a specific drama.
    *   `GET /api/people/{people_id}/filmography`: Scrape the full list of dramas, movies, and TV shows a person has appeared in, as the current endpoint only gives biographical info.
    *   `GET /api/shows/popular`: Scrape the "Most Popular" shows page.
    *   `GET /api/shows/top`: Scrape the "Top Rated" shows page.
    *   `GET /api/articles/{article_id}`: Scrape a specific news article.

### Frontend UI/UX Enhancements
*   **Status:** `PLANNING 📝`
*   **Description:** Improve the usability and developer experience of the static `index.html` documentation page to make testing and exploration easier.
*   **Key Improvements:**
    *   **Loading Indicator:** Add a spinner or "loading..." text to the response box after a 'Test' button is clicked.
    *   **Syntax Highlighting:** Integrate a lightweight library (like Prism.js) to format the JSON response with colors, making it much easier to read.
    *   **Request URL Display:** Show the full, constructed API URL that was called for each test, aiding in debugging and sharing.
    *   **Improving Details Page:** Improve the `/api/id/{param}` parameter to scrap more information.