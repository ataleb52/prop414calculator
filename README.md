# Prop 414 Tax Impact Calculator

A simple, privacy-focused web calculator to help property owners in the Tucson Unified School District (TUSD) understand how much **additional** property tax they would pay if Proposition 414 passes.

**[View Live Calculator →](https://ataleb52.github.io/prop414calculator/)**

---

## 🎯 What This Does

If you own property in Tucson Unified School District (TUSD), this calculator shows you:

> **"If Prop 414 passes, you will pay an extra $XXX/year in addition to your existing property taxes"**

That's it.

---

## 📊 What is Proposition 414?

Proposition 414 is a **Maintenance & Operations (M&amp;O) budget override** that allows TUSD to collect property taxes beyond the state-mandated limit. If approved by voters:

- **Tax Rate**: $1.0189 per $100 of Net Assessed Value (NAV)
- **Duration**: 7 years
- **Purpose**: Additional operational expenses for TUSD

Arizona law caps how much schools can collect in property taxes. A budget override lets districts exceed that cap—but only if voters approve it.

---

## 🧮 How It Works

### **Two Calculation Methods:**

#### 1. **Official Tax Value** (Most Accurate)
- Uses your property's **Net Assessed Value (NAV)** or **Limited Assessed Value (LAV)**
- This is the official county number used to calculate property taxes
- Find yours at: [Pima County Assessor](https://www.asr.pima.gov/)

**Formula:**
```
Additional Tax = (NAV ÷ 100) × $1.0189
```

#### 2. **Market Value** (Quick Estimate)
- Uses your home's estimated market value (like a Zillow/Realtor.com estimate)
- Less accurate but faster if you don't have your official tax value

**Formula:**
```
Step 1: Estimate LPV = Market Value × 0.65
Step 2: Calculate NAV = LPV × Assessment Ratio (10% residential, 16% commercial)
Step 3: Additional Tax = (NAV ÷ 100) × $1.0189
```

---

## 🛠️ Technical Details

### **Built With:**
- **HTML5** - Single-file architecture
- **Tailwind CSS** - Utility-first styling via CDN
- **Alpine.js v3** - Reactive client-side logic

### **Why Single-File?**
- No build process required
- Works offline after first load
- Easy to audit and verify calculations
- Simple to fork/modify

### **Browser Support:**
- Modern browsers (Chrome, Firefox, Safari, Edge)
- JavaScript required
- No server-side processing

---

## 📖 Usage

### **For Users:**
1. Open `index.html` in a web browser
2. Choose your input method:
   - **Official Tax Value** (if you know your NAV/LAV)
   - **Market Value** (for a quick estimate)
3. Enter your value
4. Click "Calculate"
5. See your additional tax amount

### **For Developers:**
```bash
# Clone the repository
git clone https://github.com/ataleb52/prop414calculator.git

# Open in browser
open index.html

# Or serve locally
python -m http.server 8000
# Then visit http://localhost:8000
```

---

## 📐 Calculation Sources

All calculations are based on publicly available official sources:

### **Override Rate ($1.0189)**
- Source: Pima County Voter Information Pamphlet
- [Official PDF](https://pima-county-schools.s3.amazonaws.com/downloads/49/rb251309_tucson_usd_pub_11-25_print.pdf)

### **Assessment Ratios**
- Residential (Class 3): 10%
- Commercial (Class 1): 16%
- Source: Arizona Revised Statutes
  - [ARS §42-12003](https://www.azleg.gov/viewdocument/?docName=https://www.azleg.gov/ars/42/12003.htm) (Residential)
  - [ARS §42-12001](https://www.azleg.gov/viewdocument/?docName=https://www.azleg.gov/ars/42/12001.htm) (Commercial)

### **Market Value Estimation**
- LPV conversion factor: 0.65 (65% default estimate)
- Note: This is an approximation; actual LPV varies by property

---

## ⚠️ Disclaimers

- **Not Official**: This calculator is not affiliated with, endorsed by, or representing TUSD or Pima County
- **Educational Purpose**: For informational purposes only
- **Estimates May Vary**: Market value calculations are approximations
- **Verify Important Decisions**: Consult official sources for critical financial decisions
- **No Warranty**: Provided "as-is" without guarantees of accuracy

---

## 🤝 Contributing

This is a community resource. Contributions welcome!

### **Ways to Help:**
- 🐛 Report bugs or inaccuracies
- 💡 Suggest UX improvements
- 📝 Improve documentation
- 🔍 Verify calculations
- 🌍 Add translations

### **To Contribute:**
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

## 📜 License

MIT License - feel free to use, modify, and distribute.

See [LICENSE](LICENSE) for full details.

---

## 🙋 FAQ

### **Q: Is my data being collected?**
A: No. Everything runs in your browser. No analytics, no tracking, no servers.

### **Q: Why should I trust this calculator?**
A: All formulas are sourced from official government documents (linked above). The code is open source and auditable in `index.html`.

### **Q: Will my taxes definitely increase by this amount?**
A: Only if Prop 414 passes. This calculator shows the **additional** amount you would pay on top of existing taxes.

### **Q: Can I use this for other school districts?**
A: No, this is specific to TUSD's Prop 414. Other districts have different rates.

---

## 📧 Contact

Built by a Pima County resident with no political affiliation.

Questions or corrections? [Open an issue](https://github.com/ataleb52/prop414calculator/issues)

---

**Made with ❤️ for the Tucson community and informed decision-making**
