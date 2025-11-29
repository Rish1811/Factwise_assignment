# Employee Directory Dashboard
A modern, interactive employee directory dashboard built with React and AG Grid. Fetch employee data from a JSON file, browse/filter/sort with ease, toggle between dark/light themes, and highlight high-salary roles. Supports multi-row selection via checkboxes and quick search.

## 📖 Description
This dashboard displays a comprehensive employee table with 20 sample records (expandable). Key highlights:
- **Dynamic Data Loading**: Fetches from `public/employees.json`.
- **Interactive Grid**: Sorting, filtering, pagination, and multi-selection.
- **Visual Enhancements**: Green badges for active status, green text for salaries > $100k, and theme-aware styling.
- **UI Polish**: Clean dashboard header with search and "New Employee" button (placeholder for future CRUD).

Perfect for HR tools, admin panels, or data visualization prototypes.

## ✨ Features
- **Data Fetching**: Loads employee data (ID, name, email, department, salary, etc.) from JSON.
- **AG Grid Integration**: Community edition with modules for sorting, filtering, and pagination (20 rows/page).
- **Theme Toggle**: Switch between dark blue (cosmic gradient) and light modes.
- **Multi-Selection**: Checkbox column for selecting multiple rows.
- **Conditional Styling**: 
  - Salaries > $100k highlighted in green text.
  - Active status as green/red badges.
  - Performance ratings color-coded (green ≥4, orange <4).
- **Search & Filter**: Global quick search + per-column filters (text, number, date, set).
- **Responsive**: Mobile-friendly layout and compact rows.
- **Custom Renderers**: Badges for status, formatted currency/dates/skills.

## 🛠 Tech Stack
- **Frontend**: React 18+ (hooks: useState, useEffect).
- **Grid**: AG Grid React (Community v31+ with Theming API).
- **Styling**: Custom CSS with CSS variables for themes.
- **Data**: Static JSON (easily replaceable with API).
- **Build Tool**: Create React App (or Vite/Webpack).

## 🚀 Quick Start

### Prerequisites
- Node.js 14+ and npm/yarn.

### Installation
1. Clone the repo:
   ```
   git clone <your-repo-url>
   cd employee-directory-dashboard
   ```

2. Install dependencies:
   ```
   npm install
   # or yarn install
   ```

3. Add sample data: Save the `employees.json` (provided in repo or docs) to `/public/employees.json`.

4. Run the app:
   ```
   npm start
   ```
   Opens at `http://localhost:3000`.

### Build for Production
```
npm run build
```
Outputs to `/build` folder—deploy to Netlify/Vercel/GitHub Pages.

## 📱 Usage
- **Browse Data**: Scroll, sort by clicking headers, filter via dropdowns.
- **Search**: Type in the header input for global matches.
- **Select Rows**: Check boxes for multi-selection (logs to console on click).
- **Toggle Theme**: Not in this code snippet—add a button if needed (see previous versions).
- **Customize**: Edit `colDefs` for new columns; replace fetch with API endpoint.

Example: Filter by "Engineering" department or search "New York" to see highlighted salaries.

## 📸 Screenshots
![Dashboard Light Mode](screenshots/light-mode.png)  
*Light mode with multi-selection and green salary highlight.*

![Dashboard Dark Mode](screenshots/dark-mode.png)  
*Dark blue theme with cosmic gradient background.*

*(Add actual screenshots to `/screenshots` folder for GitHub.)*

## 🔧 Customization
- **Add Columns**: Push new objects to `colDefs` array (e.g., `{ field: "phone", headerName: "Phone" }`).
- **API Integration**: Replace `fetch('/employees.json')` with `fetch('https://api.example.com/employees')`.
- **Export Data**: Add `gridOptions={... exportDataAsCsv: true }` and button.
- **Backend**: Connect to Firebase/Supabase for real CRUD.

## 🤝 Contributing
1. Fork the repo.
2. Create a feature branch (`git checkout -b feature/amazing-feature`).
3. Commit changes (`git commit -m 'Add amazing feature'`).
4. Push (`git push origin feature/amazing-feature`).
5. Open a Pull Request.

Report issues via GitHub Issues. Pull requests welcome!

## 📄 License
This project is MIT licensed. See [LICENSE](LICENSE) for details.

## 🙏 Acknowledgments
- [AG Grid](https://www.ag-grid.com/react-data-grid/) for the powerful grid.
- Sample data inspired by common HR datasets.

---

⭐ **Star this repo if it helps!** Questions? Open an issue. Built with ❤️ using React & AG Grid.