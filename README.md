
# FULL RESEARCH REPOSITORY SYSTEM

## FEATURES
- User Login & Signup
- Supabase Authentication
- Upload Research PDFs
- Research Dashboard
- View Uploaded PDFs
- GitHub Pages Ready

---

## SUPABASE SETUP

### 1. CREATE PROJECT
Go to:
https://supabase.com

---

### 2. CREATE STORAGE BUCKET

Bucket Name:
research-pdfs

Set:
Public Bucket = TRUE

---

### 3. CREATE DATABASE TABLE

Table Name:
researches

Columns:

id → uuid
title → text
author → text
year → integer
abstract → text
pdf_url → text
created_at → timestamp

---

### 4. REPLACE KEYS

Replace:

YOUR_SUPABASE_URL
YOUR_SUPABASE_ANON_KEY

inside:
- index.html
- dashboard.html

---

## DEPLOY TO GITHUB PAGES

1. Upload repository to GitHub
2. Open Repository Settings
3. Go to Pages
4. Select:
   Branch = main
   Folder = root
5. Save

Your site is now live.
