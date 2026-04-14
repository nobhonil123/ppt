# Intelligent Citation Generator for Academic Writing

This project is designed to help users generate citations in various styles including APA, MLA, Chicago, and IEEE. The application allows users to enter source metadata and get formatted citations as well as bibliographies.

## Project Structure

- **/pages**: Contains frontend pages for entering metadata and displaying citations.
- **/api**: Backend API routes for citation generation and data fetching.
- **/components**: Reusable UI components styled using Tailwind CSS.
- **/lib**: Core citation logic and BibTeX import/export functionality.
- **/tests**: Unit tests for the citation generator and BibTeX import/export.
- **/data**: Sample datasets for testing.

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/nobhonil123/ppt.git
   cd ppt
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run the application:
   ```bash
   npm run dev
   ```

## Running Tests

To run the unit tests, use:
```bash
npm run test
```

## API Documentation

### POST /api/citation
- Generates a citation based on the provided metadata.

### GET /api/meta
- Extracts metadata from a given DOI or URL.

## Limitations

- Currently supports only basic BibTeX import/export.
- May not handle all edge case citations. Adjustments may be necessary based on citation style guidelines.

---

Feel free to contribute to this project by submitting issues or pull requests!