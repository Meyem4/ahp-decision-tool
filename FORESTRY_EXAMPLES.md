# 📝 AHP Survey - Forestry & Environmental Examples

## 🌲 Updated for Forestry Applications

The AHP Survey tool has been updated with **forestry and environmental management** examples to better serve ecological and forest management decision-making.

---

## 🎯 Example Forestry Criteria

### **Common Forestry Management Criteria:**

1. **Average temperature** - Climate suitability
2. **Tree species** - Species diversity/composition
3. **Canopy cover** - Forest density
4. **Stand age distribution** - Age structure diversity
5. **Slope** - Terrain considerations

### **Other Forestry Examples:**

**Forest Site Selection:**
- Soil quality
- Water availability
- Accessibility
- Proximity to settlements
- Biodiversity value

**Timber Harvest Planning:**
- Tree diameter
- Stand density
- Market value
- Environmental impact
- Regeneration potential

**Conservation Priority:**
- Species richness
- Habitat quality
- Connectivity
- Threat level
- Cultural significance

**Reforestation Site:**
- Soil pH
- Drainage
- Elevation
- Aspect (direction)
- Distance to seed source

---

## 📊 Example Survey Workflow - Forest Site Assessment

### **Step 1: Define Criteria**
```
Number of Criteria: 5

Criterion 1: [Average temperature    ]
Criterion 2: [Tree species         ]
Criterion 3: [Canopy cover          ]
Criterion 4: [Stand age distribution]
Criterion 5: [Slope                 ]

[▶️ Start Pairwise Comparisons]
```

---

### **Step 2: Answer Questions**

**Question 1 of 10:** Compare Average temperature vs Tree species

```
Which criterion is more important for forest health assessment?

┌──────────────────────────────────────────────────┐
│ Average temperature is EXTREMELY more important  │ 9 │
├──────────────────────────────────────────────────┤
│ Average temperature is VERY STRONGLY more important│7│
├──────────────────────────────────────────────────┤
│ Average temperature is STRONGLY more important   │ 5 │
├──────────────────────────────────────────────────┤
│ Average temperature is MODERATELY more important │ 3 │
├──────────────────────────────────────────────────┤
│ Both are EQUALLY important                       │ 1 │
├──────────────────────────────────────────────────┤
│ Tree species is MODERATELY more important      │1/3│ ← Selected
├──────────────────────────────────────────────────┤
│ Tree species is STRONGLY more important        │1/5│
├──────────────────────────────────────────────────┤
│ Tree species is VERY STRONGLY more important   │1/7│
├──────────────────────────────────────────────────┤
│ Tree species is EXTREMELY more important       │1/9│
└──────────────────────────────────────────────────┘
```

---

### **Step 3: Export Matrix**

**Your Comparison Matrix:**
```
                  Avg Temp  Species  Canopy  Age Dist  Slope
Avg Temperature      1        3       5        7        2
Tree species      1/3       1       3        5        2
Canopy cover        1/5      1/3      1        3        1
Age distribution    1/7      1/5     1/3       1       1/3
Slope               1/2      1/2      1        3        1
```

**Export Options:**
- 📥 Export to Excel: `forest_assessment_matrix.xlsx`
- 📋 Copy to clipboard: Paste into any spreadsheet
- 🔄 Start Over: Try different comparisons

---

## 🌳 Sample Forestry Scenarios

### **Scenario 1: Carbon Sequestration Priority**
**Goal:** Identify forests with highest carbon storage potential

**Criteria:**
1. Stand age distribution (older = more carbon)
2. Tree density
3. Average tree diameter
4. Species composition (hardwood vs softwood)
5. Site productivity

**Workflow:**
1. Survey tab → Define 5 criteria
2. Compare: Age distribution > Density (moderately, 3)
3. Compare: Age distribution > Diameter (equal, 1)
4. Export matrix
5. Classic AHP → Upload & analyze
6. Result: Weights for each criterion

---

### **Scenario 2: Wildfire Risk Assessment**
**Goal:** Rank forest stands by fire risk

**Criteria:**
1. Fuel load
2. Slope
3. Aspect (south-facing = higher risk)
4. Distance to water source
5. Stand density
6. Understory vegetation

**Workflow:**
1. Survey tab → Define 6 criteria (15 comparisons)
2. Compare all pairs based on fire risk knowledge
3. Export: `wildfire_risk_matrix.xlsx`
4. Re-adjust AHP → Auto-fix if CR > 0.1
5. Result: Risk weights for each factor

---

### **Scenario 3: Sustainable Harvest Planning**
**Goal:** Balance ecological and economic factors

**Criteria:**
1. Timber volume
2. Biodiversity impact
3. Soil erosion risk
4. Regeneration capacity
5. Market access
6. Cultural value

**Workflow:**
1. Survey tab → Define 6 criteria
2. Consult with stakeholders on priorities
3. Each stakeholder completes survey
4. Export matrices: `stakeholder1.xlsx`, `stakeholder2.xlsx`, etc.
5. Fuzzy AHP → Aggregate all opinions
6. Result: Consensus weights

---

### **Scenario 4: Habitat Suitability for Species X**
**Goal:** Identify optimal habitat for endangered species

**Criteria:**
1. Canopy cover (60-80% optimal)
2. Old-growth trees presence
3. Water proximity
4. Human disturbance level
5. Connectivity to other habitats

**Workflow:**
1. Survey tab → Define 5 criteria (10 comparisons)
2. Use species ecology knowledge
3. Compare based on habitat requirements
4. Export matrix
5. ELECTRE → Compare multiple forest patches
6. Result: Best habitat locations

---

## 📚 Forestry-Specific Interpretation Guide

### **When comparing forestry criteria:**

**Ecological Criteria:**
- **Species diversity** often rated highly (foundation of ecosystem)
- **Age distribution** important for structural diversity
- **Canopy cover** affects understory and wildlife

**Management Criteria:**
- **Accessibility** (slope, roads) affects operations
- **Timber volume** balanced with sustainability
- **Regeneration** ensures future forest health

**Climate/Site Criteria:**
- **Temperature** determines species suitability
- **Slope** affects erosion, management difficulty
- **Aspect** influences microclimate, growth

---

## 🎓 Educational Examples

### **Forest Ecology Class:**
**Exercise:** Students assess forest health indicators

**Assignment:**
1. Each student surveys their criteria importance
2. Criteria: Temperature, Species, Canopy, Age, Slope
3. Export individual matrices
4. Class discussion: Why did priorities differ?
5. Aggregate in Fuzzy AHP
6. Analyze: What does the class value most?

---

### **Forest Management Workshop:**
**Activity:** Stakeholder engagement exercise

**Process:**
1. Present 6 management criteria
2. Stakeholders (loggers, conservationists, local community)
3. Each group completes survey
4. Export 3 matrices
5. Compare differences
6. Negotiate consensus weights

---

## 💡 Tips for Forestry Applications

### **Choosing Criteria:**
✓ **Measurable** - Can be quantified or assessed
✓ **Independent** - Not highly correlated
✓ **Relevant** - Directly impact decision goal
✓ **Comprehensive** - Cover all important aspects
✓ **Manageable** - 3-7 criteria ideal (not too many)

### **Making Comparisons:**
✓ Use **field experience** and **scientific literature**
✓ Consider **local conditions** (region-specific)
✓ Think about **temporal scale** (short vs long term)
✓ Balance **ecological** and **socioeconomic** factors
✓ Consult **multiple experts** when uncertain

### **Common Mistakes:**
✗ Too many criteria (>10 = too complex)
✗ Overlapping criteria (e.g., "species diversity" + "biodiversity")
✗ Forgetting about scale (landscape vs stand level)
✗ Ignoring stakeholder perspectives
✗ Not validating with ground truth

---

## 📊 Real-World Application Examples

### **Example 1: National Forest Planning**
**Context:** USDA Forest Service site assessment

**Criteria Used:**
- Soil productivity index
- Water yield potential
- Recreation opportunity
- Timber value
- Wildlife habitat quality
- Fire risk
- Cultural resource importance

**Method:** Survey → Fuzzy AHP (multiple planners)
**Result:** Priority ranking for management zones

---

### **Example 2: Conservation NGO**
**Context:** Protected area expansion planning

**Criteria Used:**
- Species endemism
- Habitat connectivity
- Threat pressure
- Restoration feasibility
- Community support
- Cost of protection

**Method:** Survey → ELECTRE (compare 12 candidate sites)
**Result:** Top 3 sites for protection

---

### **Example 3: Private Timberland Owner**
**Context:** Sustainable harvest certification

**Criteria Used:**
- Timber volume
- Regeneration success
- Soil compaction risk
- Stream buffer compliance
- Cost effectiveness

**Method:** Survey → Re-adjust AHP (if CR > 0.1)
**Result:** Optimal harvest rotation age

---

## 🌍 Regional Adaptations

### **Tropical Forests:**
- Criteria: Species richness, Biomass, Rainfall, Soil depth, Deforestation pressure

### **Boreal Forests:**
- Criteria: Temperature, Growing season, Permafrost, Fire frequency, Carbon storage

### **Temperate Forests:**
- Criteria: Four-season variation, Hardwood/softwood mix, Recreational value, Water quality

### **Mediterranean Forests:**
- Criteria: Drought tolerance, Fire regime, Erosion control, Biodiversity hotspots

---

## ✅ Summary

The AHP Survey tool is now optimized for **forestry and environmental applications** with:

✅ **Forestry-relevant examples** (temperature, species, canopy, age, slope)
✅ **Clear placeholder text** for environmental criteria
✅ **Applicable to any forest management decision**
✅ **Educational and professional use cases**
✅ **Real-world scenario examples**

**Perfect for:**
- Forest site assessment
- Habitat evaluation
- Sustainable management planning
- Conservation prioritization
- Climate change adaptation
- Stakeholder engagement
- Ecological research
- Forest certification
- Policy development

---

## 🚀 Quick Start with Forestry Data

```
1. Open ahp-unified.html
2. Click Survey tab (📝 Gold)
3. Select 5 criteria
4. Enter forestry criteria:
   - Average temperature
   - Tree species
   - Canopy cover
   - Stand age distribution
   - Slope
5. Click "Start Pairwise Comparisons"
6. Answer 10 comparison questions
7. Export: forest_criteria_matrix.xlsx
8. Upload to any AHP tool for analysis
```

**Your forestry decision-making toolkit is ready!** 🌲
