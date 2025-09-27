# Bank Statement PDF to Excel Converter

A single-file, ready-to-deploy landing page for converting bank statement PDFs to Excel/CSV files using OCR technology.

## Features

- **Mobile-first responsive design** using Bootstrap 5
- **Advanced OCR technology** with PDF.js and Tesseract.js
- **Batch processing** for multiple PDF files
- **Multiple export formats** (Excel .xlsx and CSV)
- **Secure & private** - all processing happens in the browser
- **Contact form** with Netlify support
- **SEO-friendly** with proper meta tags
- **Smooth scroll navigation**
- **Professional modern design** with Google Fonts (Poppins & Open Sans)
- **Font Awesome icons**

## Bank Statement Transaction Extraction Rules

The application follows specific formatting rules for extracted transactions:

### Column Rules

1. **DATE** - Format: DD-MMM-YYYY (e.g., 05-Jul-2024)
2. **PARTICULARS** - Consolidated descriptions with standardized keywords
3. **CHQ.NO.** - Cheque number if applicable, empty string otherwise
4. **WITHDRAW** - Numeric with two decimal places, 0.00 if no withdrawal
5. **DEPOSIT** - Numeric with two decimal places, 0.00 if no deposit
6. **BALANCE** - Running balance with two decimal places

### Core Integrity Rules

- Transactions sorted in chronological order
- WITHDRAW and DEPOSIT are mutually exclusive
- CHQ.NO. only populated for cheque-based transactions
- All PARTICULARS are single-line entries

## Technologies Used

- **HTML5** with semantic markup
- **CSS3** with custom properties and responsive design
- **Bootstrap 5** for mobile-first responsive layout
- **JavaScript ES6+** for functionality
- **PDF.js** for PDF parsing
- **Tesseract.js** for OCR (Optical Character Recognition)
- **SheetJS** for Excel export
- **Google Fonts** (Poppins & Open Sans)
- **Font Awesome** for icons

## Deployment Instructions

### GitHub Pages Deployment

1. **Create a new GitHub repository:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Bank Statement Converter"
   git branch -M main
   git remote add origin https://github.com/yourusername/bank-statement-converter.git
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Go to your repository settings
   - Scroll down to "Pages" section
   - Select "Deploy from a branch"
   - Choose "main" branch and "/ (root)" folder
   - Click "Save"

3. **Your site will be available at:**
   ```
   https://yourusername.github.io/bank-statement-converter/
   ```

### Alternative Deployment Options

#### Netlify
1. Drag and drop the project folder to [Netlify Drop](https://app.netlify.com/drop)
2. The contact form will work automatically with Netlify Forms

#### Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in the project directory
3. Follow the prompts

#### Any Static Host
Simply upload the `index.html` file to any static hosting service:
- GitHub Pages
- Netlify
- Vercel
- Firebase Hosting
- Surge.sh
- Neocities

## Local Development

1. **Clone or download the repository**
2. **Start a local server:**
   ```bash
   # Using Python
   python3 -m http.server 8080
   
   # Using Node.js
   npx http-server -p 8080
   
   # Using PHP
   php -S localhost:8080
   ```
3. **Open browser and navigate to:** `http://localhost:8080`

## File Structure

```
bank-statement-converter/
├── index.html          # Main application file (single-file deployment)
├── README.md          # This file
└── screenshots/       # Optional: Screenshots for documentation
```

## Browser Compatibility

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## License

This project uses only free & open-source libraries:

- Bootstrap 5 (MIT License)
- PDF.js (Apache License 2.0)
- Tesseract.js (Apache License 2.0)
- SheetJS (Apache License 2.0)
- Font Awesome (Font Awesome Free License)
- Google Fonts (Open Font License)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Support

For issues or questions, please use the contact form on the website or create an issue in the GitHub repository.

---

**Built with ❤️ using free & open-source libraries**

