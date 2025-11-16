# S3-Leaks Command Reference Guide

Complete reference guide for working with the s3-leaks repository, including Git operations, data analysis commands, and contributor workflows.

---

## Table of Contents

1. [Repository Setup](#repository-setup)
2. [Basic Git Operations](#basic-git-operations)
3. [Contributing Workflow](#contributing-workflow)
4. [Data Analysis Commands](#data-analysis-commands)
5. [Searching and Filtering](#searching-and-filtering)
6. [Content Extraction](#content-extraction)
7. [Validation and Testing](#validation-and-testing)
8. [Automation Scripts](#automation-scripts)
9. [Troubleshooting](#troubleshooting)

---

## Repository Setup

### Clone the Repository

**Basic Clone:**
```bash
git clone https://github.com/siddeyg/s3-leaks.git
cd s3-leaks
```

**Clone with Specific Branch:**
```bash
git clone -b master https://github.com/siddeyg/s3-leaks.git
cd s3-leaks
```

**Clone for Contributing:**
```bash
# Fork the repo first on GitHub, then:
git clone https://github.com/YOUR_USERNAME/s3-leaks.git
cd s3-leaks
git remote add upstream https://github.com/siddeyg/s3-leaks.git
```

### Initial Setup

**Verify Repository:**
```bash
# Check repository status
git status

# View repository structure
ls -la

# Check README exists
cat README.md | head -20
```

**Configure Git:**
```bash
# Set your identity
git config user.name "Your Name"
git config user.email "your.email@example.com"

# View current configuration
git config --list
```

---

## Basic Git Operations

### Checking Repository Status

**View Current Status:**
```bash
git status
```
*Shows modified files, staging area, and current branch*

**View Commit History:**
```bash
# Last 10 commits
git log --oneline -10

# Detailed last 5 commits
git log -5

# Show commits with file changes
git log --stat
```

**View Branches:**
```bash
# List local branches
git branch

# List all branches (local and remote)
git branch -a

# Show current branch
git rev-parse --abbrev-ref HEAD
```

### Updating Your Repository

**Fetch Latest Changes:**
```bash
# Fetch from origin
git fetch origin

# Fetch all remotes
git fetch --all
```

**Pull Latest Changes:**
```bash
# Pull current branch
git pull origin master

# Pull with rebase
git pull --rebase origin master
```

**Sync with Upstream (Forked Repos):**
```bash
# Fetch upstream changes
git fetch upstream

# Merge upstream master into your branch
git checkout master
git merge upstream/master

# Push updates to your fork
git push origin master
```

---

## Contributing Workflow

### Step-by-Step Contribution Process

#### 1. Create a New Branch

**For New Incident:**
```bash
# Create and switch to new branch
git checkout -b add-incident-2020-08-example

# Verify branch
git branch
```

**Naming Conventions:**
- `add-incident-YYYY-MM-description`
- `fix-incident-organization-name`
- `update-documentation`

#### 2. Make Your Changes

**Edit README.md:**
```bash
# Open in your preferred editor
nano README.md
# or
vim README.md
# or
code README.md
```

**Add New S3 Leak Entry:**
```markdown
| Aug2020 | <a href="URL">Brief description</a> | Detailed notes |
```

**Format Requirements:**
- Date: MonthYear (e.g., "Aug2020")
- Description: HTML anchor tag with URL and description
- Notes: Additional context about data exposed

#### 3. Review Your Changes

**Check What Changed:**
```bash
# View changes
git diff

# View changes for specific file
git diff README.md

# Colorized diff
git diff --color
```

**Verify Format:**
```bash
# Count table entries
grep -c "^|" README.md

# Check for malformed links
grep -n "<a href" README.md

# Validate markdown syntax (if markdown linter installed)
markdownlint README.md
```

#### 4. Stage Your Changes

**Stage Modified Files:**
```bash
# Stage README.md
git add README.md

# Stage all changes
git add .

# Interactive staging
git add -p
```

**Verify Staging:**
```bash
# Show staged changes
git status

# Show staged diff
git diff --staged
```

#### 5. Commit Your Changes

**Create Commit:**
```bash
# Commit with inline message
git commit -m "Add incident: SeniorAdvisor S3 leak Aug 2020"

# Commit with detailed message
git commit
# Opens editor for multi-line message
```

**Good Commit Messages:**
```bash
# Adding new incident
git commit -m "Add incident: Company XYZ data leak (Month Year)"

# Fixing existing entry
git commit -m "Fix: Correct data volume for Verizon incident"

# Updating documentation
git commit -m "Update: Add source link for Accenture breach"

# Multiple changes
git commit -m "Add incidents: Three new 2019 leaks from UpGuard reports"
```

**Commit Message Template:**
```
Brief summary (50 chars or less)

More detailed explanation if needed:
- What was added/changed
- Source of information
- Verification details
```

#### 6. Push Your Branch

**Push to Your Fork:**
```bash
# First time pushing branch
git push -u origin add-incident-2020-08-example

# Subsequent pushes
git push
```

**With Network Retry (Recommended):**
```bash
# Retry with exponential backoff if network fails
git push -u origin add-incident-2020-08-example || \
  (sleep 2 && git push -u origin add-incident-2020-08-example) || \
  (sleep 4 && git push -u origin add-incident-2020-08-example) || \
  (sleep 8 && git push -u origin add-incident-2020-08-example)
```

#### 7. Create Pull Request

**Via GitHub Web Interface:**
1. Navigate to your fork on GitHub
2. Click "Compare & pull request" button
3. Fill in PR details:
   - Title: "Add incident: [Brief description]"
   - Description: Include source verification
4. Submit pull request

**Via GitHub CLI (if installed):**
```bash
# Install GitHub CLI first (https://cli.github.com/)
gh pr create --title "Add incident: SeniorAdvisor leak" \
  --body "Added August 2020 SeniorAdvisor S3 leak. Source: hackread.com"

# Interactive PR creation
gh pr create
```

### Advanced Contribution Workflows

**Amending Last Commit:**
```bash
# Make additional changes
nano README.md

# Stage changes
git add README.md

# Amend previous commit (only if not pushed!)
git commit --amend

# Push amended commit (requires force push)
git push --force-with-lease
```

**Squashing Multiple Commits:**
```bash
# Interactive rebase for last 3 commits
git rebase -i HEAD~3

# In editor, change 'pick' to 'squash' for commits to combine
# Save and exit, then edit combined commit message
```

**Rebasing on Latest Master:**
```bash
# Fetch latest changes
git fetch upstream

# Rebase your branch
git rebase upstream/master

# Resolve conflicts if any
git status
# Edit conflicted files
git add .
git rebase --continue

# Push rebased branch
git push --force-with-lease
```

---

## Data Analysis Commands

### Statistical Analysis

**Count Total Incidents:**
```bash
# Count S3 leak entries (excluding header rows)
grep "^|" README.md | grep -v "Date" | grep -v "^| ---" | wc -l
```

**Count by Year:**
```bash
# Incidents in 2017
grep "2017" README.md | grep "^|" | wc -l

# Incidents in 2020
grep "2020" README.md | grep "^|" | wc -l

# All years
for year in {2013..2020}; do
  count=$(grep "$year" README.md | grep "^|" | wc -l)
  echo "$year: $count incidents"
done
```

**Count by Source:**
```bash
# ZDNet articles
grep -i "zdnet" README.md | wc -l

# UpGuard reports
grep -i "upguard" README.md | wc -l

# The Register articles
grep -i "theregister" README.md | wc -l
```

### Data Extraction

**Extract All URLs:**
```bash
# Extract all incident URLs
grep -o 'href="[^"]*"' README.md | sed 's/href="//;s/"//' > incident_urls.txt

# View first 10 URLs
head -10 incident_urls.txt
```

**Extract All Organizations:**
```bash
# Extract company/organization names (requires manual parsing)
grep "^|" README.md | cut -d'|' -f3 | grep -o ">[^<]*</a>" | sed 's/>//;s/<\/a>//' > organizations.txt

# View unique organizations
sort organizations.txt | uniq
```

**Extract by Data Type:**
```bash
# Incidents involving SSNs
grep -i "SSN\|social security" README.md

# Healthcare data breaches
grep -i "medical\|patient\|health\|HIPAA" README.md

# Financial data
grep -i "credit\|financial\|bank" README.md

# Government data
grep -i "government\|NSA\|defense\|clearance" README.md
```

### Creating Summary Reports

**Generate Incident Summary:**
```bash
# Create summary file
echo "S3-Leaks Summary Report" > summary.txt
echo "Generated: $(date)" >> summary.txt
echo "" >> summary.txt
echo "Total S3 Incidents: $(grep "^|" README.md | grep -v "Date" | grep -v "^| ---" | wc -l)" >> summary.txt
echo "Total Elasticsearch Incidents: $(grep -A 100 "## Elastic Search" README.md | grep "^|" | grep -v "Date" | grep -v "^| ---" | wc -l)" >> summary.txt
echo "" >> summary.txt
echo "Incidents by Year:" >> summary.txt

for year in {2013..2020}; do
  count=$(grep "$year" README.md | grep "^|" | wc -l)
  if [ $count -gt 0 ]; then
    echo "  $year: $count" >> summary.txt
  fi
done

cat summary.txt
```

**Export to CSV:**
```bash
# Extract incidents to CSV (basic)
echo "Date,Description,URL,Notes" > incidents.csv

# Process each incident line (requires careful parsing)
grep "^|" README.md | grep -v "Date" | grep -v "^| ---" | \
  while IFS='|' read -r _ date desc notes _; do
    # Clean and format (basic example)
    date_clean=$(echo "$date" | xargs)
    url=$(echo "$desc" | grep -o 'href="[^"]*"' | sed 's/href="//;s/"//')
    desc_clean=$(echo "$desc" | sed 's/<[^>]*>//g' | xargs)
    notes_clean=$(echo "$notes" | xargs)
    echo "\"$date_clean\",\"$desc_clean\",\"$url\",\"$notes_clean\"" >> incidents.csv
  done

# View CSV
head -10 incidents.csv
```

---

## Searching and Filtering

### Basic Search Operations

**Search for Organization:**
```bash
# Case-insensitive search
grep -i "verizon" README.md

# With line numbers
grep -n -i "verizon" README.md

# Show context (2 lines before and after)
grep -C 2 -i "verizon" README.md
```

**Search by Date:**
```bash
# Specific month/year
grep "Aug2020" README.md

# Any 2017 incident
grep "2017" README.md

# Multiple years
grep -E "2019|2020" README.md
```

**Search by Keyword:**
```bash
# Medical/healthcare incidents
grep -i "medical\|patient\|healthcare" README.md

# Credential exposure
grep -i "password\|credential\|key" README.md

# Government/defense
grep -i "government\|defense\|NSA\|army" README.md
```

### Advanced Grep Patterns

**Regular Expression Search:**
```bash
# Find incidents with GB data volumes
grep -E "[0-9]+ GB" README.md

# Find incidents with million-scale impacts
grep -i "million" README.md

# Find Fortune 100 companies
grep -i "fortune" README.md
```

**Multiple Criteria:**
```bash
# 2017 healthcare incidents
grep "2017" README.md | grep -i "medical\|patient\|health"

# Large data volumes (>100GB)
grep -E "1[0-9]{2} GB|[2-9][0-9]{2} GB" README.md

# Government incidents with credentials
grep -i "government" README.md | grep -i "password\|credential"
```

### Output Formatting

**Highlighted Results:**
```bash
# Color highlighting (most terminals)
grep --color=always -i "verizon" README.md

# Export with colors preserved
grep --color=always -i "verizon" README.md | less -R
```

**Count Matches:**
```bash
# Count matching lines
grep -c "2017" README.md

# Count matching incidents
grep -c "^|" README.md
```

**Only Show Matches:**
```bash
# Only show matched text, not full line
grep -o "https://[^\"]*" README.md

# Unique matches only
grep -o "https://[^\"]*" README.md | sort | uniq
```

---

## Content Extraction

### Extract Specific Fields

**Extract Dates:**
```bash
# All incident dates
grep "^|" README.md | grep -v "Date" | grep -v "^| ---" | cut -d'|' -f2 | xargs | tr ' ' '\n'

# Sort chronologically (approximate)
grep "^|" README.md | grep -v "Date" | grep -v "^| ---" | cut -d'|' -f2 | sort
```

**Extract URLs:**
```bash
# All URLs
grep -o 'href="[^"]*"' README.md | sed 's/href="//;s/"//'

# URLs by domain
grep -o 'href="[^"]*"' README.md | sed 's/href="//;s/"//' | grep "zdnet.com"

# Count URLs by domain
grep -o 'href="[^"]*"' README.md | sed 's/href="//;s/"//' | \
  sed 's|https\?://||' | cut -d'/' -f1 | sort | uniq -c | sort -rn
```

**Extract Descriptions:**
```bash
# Extract link text (descriptions)
grep -o '>[^<]*</a>' README.md | sed 's/>//;s/<\/a>//'

# Count word frequency in descriptions
grep -o '>[^<]*</a>' README.md | sed 's/>//;s/<\/a>//' | \
  tr ' ' '\n' | tr '[:upper:]' '[:lower:]' | sort | uniq -c | sort -rn | head -20
```

### Data Transformation

**Convert to JSON (Simple):**
```bash
# Basic JSON structure (requires jq for proper formatting)
echo '{"incidents": [' > incidents.json

grep "^|" README.md | grep -v "Date" | grep -v "^| ---" | \
  while IFS='|' read -r _ date desc notes _; do
    date_clean=$(echo "$date" | xargs | sed 's/"//g')
    url=$(echo "$desc" | grep -o 'href="[^"]*"' | sed 's/href="//;s/"//')
    desc_text=$(echo "$desc" | sed 's/<[^>]*>//g' | xargs | sed 's/"//g')
    notes_clean=$(echo "$notes" | xargs | sed 's/"//g')

    echo "  {" >> incidents.json
    echo "    \"date\": \"$date_clean\"," >> incidents.json
    echo "    \"description\": \"$desc_text\"," >> incidents.json
    echo "    \"url\": \"$url\"," >> incidents.json
    echo "    \"notes\": \"$notes_clean\"" >> incidents.json
    echo "  }," >> incidents.json
  done

# Remove trailing comma and close JSON
sed -i '$ s/,$//' incidents.json
echo ']}' >> incidents.json
```

**Convert to Plain Text:**
```bash
# Simple text list
grep "^|" README.md | grep -v "Date" | grep -v "^| ---" | \
  sed 's/<[^>]*>//g' | sed 's/|/ - /g' > incidents.txt

cat incidents.txt
```

---

## Validation and Testing

### Link Validation

**Check for Broken Links:**
```bash
# Extract all URLs
grep -o 'href="[^"]*"' README.md | sed 's/href="//;s/"//' > urls_to_check.txt

# Check each URL (requires curl)
while read url; do
  status=$(curl -o /dev/null -s -w "%{http_code}" "$url")
  if [ "$status" -ne 200 ]; then
    echo "BROKEN: $status - $url"
  else
    echo "OK: $url"
  fi
done < urls_to_check.txt
```

**Check for Duplicate URLs:**
```bash
# Find duplicate URLs
grep -o 'href="[^"]*"' README.md | sed 's/href="//;s/"//' | sort | uniq -d
```

### Format Validation

**Check Table Structure:**
```bash
# Count columns in each row (should all be 5: |Date|Desc|Notes|)
grep "^|" README.md | grep -v "^| ---" | awk -F'|' '{print NF}' | sort | uniq -c

# Expected output: all rows should have same column count
```

**Validate Date Format:**
```bash
# Check for inconsistent date formats
grep "^|" README.md | grep -v "Date" | grep -v "^| ---" | cut -d'|' -f2 | \
  grep -v -E "^[A-Z][a-z]{2,8}[0-9]{4}$" | xargs
```

**Check for Empty Fields:**
```bash
# Find entries with empty notes
grep "^|" README.md | grep -v "Date" | grep -v "^| ---" | grep "| *|"
```

### Markdown Linting

**Using markdownlint (if installed):**
```bash
# Install markdownlint-cli
npm install -g markdownlint-cli

# Lint README
markdownlint README.md

# Auto-fix issues
markdownlint --fix README.md
```

---

## Automation Scripts

### Automated Summary Script

**Create `generate-summary.sh`:**
```bash
#!/bin/bash
# Generate S3-Leaks Summary Report

OUTPUT="summary-report.txt"
DATE=$(date "+%Y-%m-%d %H:%M:%S")

echo "S3-LEAKS SUMMARY REPORT" > $OUTPUT
echo "=======================" >> $OUTPUT
echo "Generated: $DATE" >> $OUTPUT
echo "" >> $OUTPUT

# Total counts
S3_COUNT=$(grep "^|" README.md | grep -v "Date" | grep -v "^| ---" | grep -v "## Elastic" | wc -l)
ES_COUNT=$(grep -A 100 "## Elastic Search" README.md | grep "^|" | grep -v "Date" | grep -v "^| ---" | wc -l)

echo "OVERALL STATISTICS" >> $OUTPUT
echo "-------------------" >> $OUTPUT
echo "Total S3 Incidents: $S3_COUNT" >> $OUTPUT
echo "Total Elasticsearch Incidents: $ES_COUNT" >> $OUTPUT
echo "Combined Total: $((S3_COUNT + ES_COUNT))" >> $OUTPUT
echo "" >> $OUTPUT

# By year
echo "INCIDENTS BY YEAR" >> $OUTPUT
echo "------------------" >> $OUTPUT
for year in {2013..2020}; do
  count=$(grep "$year" README.md | grep "^|" | wc -l)
  if [ $count -gt 0 ]; then
    printf "%d: %2d incidents\n" $year $count >> $OUTPUT
  fi
done
echo "" >> $OUTPUT

# Top sources
echo "TOP NEWS SOURCES" >> $OUTPUT
echo "----------------" >> $OUTPUT
grep -o 'href="[^"]*"' README.md | sed 's/href="//;s/"//' | \
  sed 's|https\?://||' | sed 's|www\.||' | cut -d'/' -f1 | \
  sort | uniq -c | sort -rn | head -10 >> $OUTPUT
echo "" >> $OUTPUT

# Keywords
echo "DATA TYPES EXPOSED" >> $OUTPUT
echo "------------------" >> $OUTPUT
echo -n "SSN/Social Security: " >> $OUTPUT
grep -ic "SSN\|social security" README.md >> $OUTPUT
echo -n "Medical/Healthcare: " >> $OUTPUT
grep -ic "medical\|patient\|health" README.md >> $OUTPUT
echo -n "Financial/Credit: " >> $OUTPUT
grep -ic "credit\|financial\|bank" README.md >> $OUTPUT
echo -n "Passwords/Credentials: " >> $OUTPUT
grep -ic "password\|credential\|key" README.md >> $OUTPUT
echo -n "Government/Defense: " >> $OUTPUT
grep -ic "government\|NSA\|defense\|army" README.md >> $OUTPUT

echo "" >> $OUTPUT
echo "Report saved to: $OUTPUT"
cat $OUTPUT
```

**Make executable and run:**
```bash
chmod +x generate-summary.sh
./generate-summary.sh
```

### Automated Contribution Checker

**Create `check-pr.sh`:**
```bash
#!/bin/bash
# Validate contribution before submitting PR

echo "Checking your changes..."
echo ""

# Check if README.md was modified
if git diff --name-only | grep -q "README.md"; then
  echo "✓ README.md modified"
else
  echo "✗ No changes to README.md detected"
  exit 1
fi

# Check table format
COLS=$(git diff README.md | grep "^+|" | grep -v "^+| ---" | \
       awk -F'|' '{print NF}' | sort | uniq)

if [ "$COLS" == "5" ]; then
  echo "✓ Table format correct (5 columns)"
else
  echo "✗ Table format error (expected 5 columns, found: $COLS)"
  exit 1
fi

# Check for URLs
if git diff README.md | grep "^+" | grep -q 'href="http'; then
  echo "✓ URL link found"
else
  echo "⚠ No URL link found - is this intentional?"
fi

# Check for date format
if git diff README.md | grep "^+|" | grep -qE "\|[A-Z][a-z]{2,8}[0-9]{4}"; then
  echo "✓ Date format looks correct"
else
  echo "⚠ Date format may be incorrect"
fi

echo ""
echo "Validation complete!"
echo ""
echo "Next steps:"
echo "1. Review changes: git diff README.md"
echo "2. Stage changes: git add README.md"
echo "3. Commit: git commit -m 'Add incident: [description]'"
echo "4. Push: git push origin [branch-name]"
echo "5. Create PR on GitHub"
```

**Make executable and run:**
```bash
chmod +x check-pr.sh
./check-pr.sh
```

---

## Troubleshooting

### Common Git Issues

**Problem: Merge Conflicts**
```bash
# Check conflict status
git status

# View conflicts
cat README.md | grep -A 5 -B 5 "<<<<<<<<"

# Resolve conflicts manually
nano README.md
# Edit file to remove conflict markers and choose correct version

# Mark as resolved
git add README.md
git commit -m "Resolve merge conflict"
```

**Problem: Detached HEAD**
```bash
# Check current state
git status

# Create branch from current position
git checkout -b recovery-branch

# Or return to master
git checkout master
```

**Problem: Accidental Commit**
```bash
# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes) - DANGEROUS
git reset --hard HEAD~1

# Undo commit and edit
git commit --amend
```

**Problem: Push Rejected**
```bash
# Fetch latest changes first
git fetch origin

# Rebase your changes
git rebase origin/master

# Resolve conflicts if any
git status
# Fix conflicts
git add .
git rebase --continue

# Try push again
git push origin your-branch
```

### Network Issues

**Problem: Slow Clone/Push**
```bash
# Use shallow clone
git clone --depth 1 https://github.com/siddeyg/s3-leaks.git

# Increase buffer size
git config --global http.postBuffer 524288000
```

**Problem: Connection Timeout**
```bash
# Increase timeout
git config --global http.lowSpeedLimit 0
git config --global http.lowSpeedTime 999999

# Retry with exponential backoff
for i in 1 2 4 8; do
  git push && break || sleep $i
done
```

### Data Extraction Issues

**Problem: Special Characters in grep**
```bash
# Escape special characters
grep "password\|credential" README.md

# Use fixed strings (no regex)
grep -F "price|volume" README.md

# Use Perl regex for complex patterns
grep -P "(?=.*password)(?=.*exposed)" README.md
```

**Problem: Large Output**
```bash
# Paginate with less
grep "2017" README.md | less

# Save to file
grep "2017" README.md > 2017_incidents.txt

# Count instead of showing
grep -c "2017" README.md
```

---

## Best Practices

### Git Workflow

1. **Always pull before starting work**
```bash
git pull origin master
```

2. **Create feature branches**
```bash
git checkout -b descriptive-branch-name
```

3. **Commit frequently with clear messages**
```bash
git commit -m "Clear, descriptive message"
```

4. **Review before pushing**
```bash
git diff
git log -1
```

5. **Keep commits atomic**
- One logical change per commit
- Don't mix unrelated changes

### Data Analysis

1. **Verify before analyzing**
```bash
file README.md  # Check file type
wc -l README.md # Check line count
```

2. **Test commands on small datasets first**
```bash
head -20 README.md | grep "pattern"
```

3. **Save results**
```bash
command > output.txt  # Always save analysis results
```

4. **Document your commands**
```bash
# Create analysis log
echo "# Analysis run on $(date)" > analysis.log
echo "grep '2017' README.md | wc -l" >> analysis.log
```

### Contributing

1. **Check existing issues/PRs first**
2. **Verify incident sources**
3. **Follow format exactly**
4. **Test your changes**
5. **Write clear PR descriptions**

---

## Quick Reference

### Most Common Commands

```bash
# Clone repo
git clone https://github.com/siddeyg/s3-leaks.git

# Check status
git status

# Create branch
git checkout -b branch-name

# View changes
git diff

# Stage and commit
git add README.md
git commit -m "message"

# Push
git push origin branch-name

# Count incidents
grep -c "^|" README.md

# Search organization
grep -i "company" README.md

# Extract URLs
grep -o 'href="[^"]*"' README.md
```

---

**Last Updated:** November 16, 2025
**Version:** 1.0
**For:** s3-leaks project
