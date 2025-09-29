# Formly Demo (Angular 16/17 with Formly v6)

This is a demo Angular application showcasing **dynamic forms** using 
[ngx-formly](https://formly.dev) (version 6).  
It demonstrates:

- Dynamic forms built with **Formly v6** and Bootstrap UI.
- **10 different input types** (`text`, `email`, `number`, `password`, `date`, `textarea`, `select`, etc.)  
  implemented as **separate reusable components** extending `FieldType<FieldTypeConfig>`.
- **Conditional field visibility** (e.g., "State" only appears when "Country" is `India`).
- A **service layer** to capture form submission and display JSON output.

### Features
- ✅ Custom reusable Formly field type components.  
- ✅ Modular **NgModule-based app** (no standalone).  
- ✅ Conditional logic with `hideExpression`.  
- ✅ Example service (`FormDataService`) to process form data.  
- ✅ Bootstrap 5 styling.  

### Running the App

```bash
# Clone repository
git clone https://github.com/<your-username>/<your-repo>.git

cd formly-demo

# Install dependencies
npm install

# Start development server
ng serve
