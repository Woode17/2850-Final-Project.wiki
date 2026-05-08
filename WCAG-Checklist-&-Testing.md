# WCAG Testing Checklist
 
## Overview
This document contains the WCAG accessibility testing checklist for the flight booking system, showing both initial assessment and final verification after improvements.
 
---
 
## Initial WCAG Testing Checklist
 
### Keyboard Accessibility
 
| Check | Criterion | Level | Pass/Fail | Notes |
|-------|-----------|-------|-----------|-------|
| K1 | 2.1.1 All actions keyboard accessible | A | **FAIL** | Departure date not accessible by keyboard on homepage |
| K2 | 2.4.7 Focus visible | AA | **FAIL** | Admin page export CSV button: black button with black outline, focus not visible |
| K3 | No keyboard traps | A | **PASS** | No pages have keyboard traps |
| K4 | Logical tab order | A | **PASS** | All pages have logical tab order |
| K5 | Skip links present | AA | **FAIL** | No skip links present on any pages |
 
### Forms
 
| Check | Criterion | Level | Pass/Fail | Notes |
|-------|-----------|-------|-----------|-------|
| F1 | 3.3.2 Labels present | A | **FAIL** | Some select inputs have no associated label |
| F2 | 3.3.1 Errors identified | A | **PASS** | Errors are detected and described in text |
| F3 | 4.1.2 Name/role/value | A | **PASS** | Form elements have associated labels |
 
### Dynamic Content
 
| Check | Criterion | Level | Pass/Fail | Notes |
|-------|-----------|-------|-----------|-------|
| D1 | 4.1.3 Status messages | AA | **FAIL** | Select/fail results not announced sometimes |
| D2 | Live regions work | AA | **FAIL** | Some elements aren't labelled so live regions don't work for all elements |
| D3 | Focus management | A | **FAIL** | When selecting flight and fare tier pop-up shows, focus goes behind pop-up |
 
### Visual/Contrast
 
| Check | Criterion | Level | Pass/Fail | Notes |
|-------|-----------|-------|-----------|-------|
| V1 | 1.4.3 Contrast minimum | AA | **FAIL** | Most pages have at least one contrast issue |
| V2 | 1.4.4 Resize text | AA | **PASS** | All page content is usable at 200% zoom |
| V3 | 1.4.11 Non-text contrast | AA | **FAIL** | Admin page: black button with non-visible outline (colour too similar) |
 
### Semantic
 
| Check | Criterion | Level | Pass/Fail | Notes |
|-------|-----------|-------|-----------|-------|
| S1 | 1.3.1 Headings hierarchy | A | **PASS** | Some pages have skipped heading levels (but not failing) |
| S2 | 2.4.1 Bypass blocks | A | **FAIL** | No skip links present |
| S3 | 1.1.1 Alt text | A | **PASS** | Flight map provides alternative text |
 
### Initial Checklist Summary
 
**Total Checks:** 17  
**Passing:** 7 (41%)  
**Failing:** 10 (59%)  
**Level A Issues:** 5  
**Level AA Issues:** 5
 
---
 
## Final WCAG Testing Checklist
 
### Keyboard Accessibility
 
| Check | Criterion | Level | Pass/Fail | Notes |
|-------|-----------|-------|-----------|-------|
| K1 | 2.1.1 All actions keyboard accessible | A | **PASS** | All actions now accessible via keyboard, including flight search |
| K2 | 2.4.7 Focus visible | AA | **PASS** | Visible focus on all elements, including admin buttons |
| K3 | No keyboard traps | A | **PASS** | No pages have keyboard traps |
| K4 | Logical tab order | A | **PASS** | All pages have logical tab order |
| K5 | Skip links present | AA | **PASS** | Skip links now present on all pages |
 
### Forms
 
| Check | Criterion | Level | Pass/Fail | Notes |
|-------|-----------|-------|-----------|-------|
| F1 | 3.3.2 Labels present | A | **PASS** | All elements now correctly labelled |
| F2 | 3.3.1 Errors identified | A | **PASS** | Errors detected and described in text |
| F3 | 4.1.2 Name/role/value | A | **PASS** | Form elements have associated labels |
 
### Dynamic Content
 
| Check | Criterion | Level | Pass/Fail | Notes |
|-------|-----------|-------|-----------|-------|
| D1 | 4.1.3 Status messages | AA | **PASS** | Status messages properly announced to screen readers |
| D2 | Live regions work | AA | **PASS** | All live regions working correctly for dynamic updates |
| D3 | Focus management | A | **PASS** | Focus correctly managed for all pages and pop-ups |
 
### Visual/Contrast
 
| Check | Criterion | Level | Pass/Fail | Notes |
|-------|-----------|-------|-----------|-------|
| V1 | 1.4.3 Contrast minimum | AA | **PASS** | All pages and elements meet minimum contrast requirements |
| V2 | 1.4.4 Resize text | AA | **PASS** | All page content usable at 200% zoom |
| V3 | 1.4.11 Non-text contrast | AA | **PASS** | All elements have good contrast |
 
### Semantic
 
| Check | Criterion | Level | Pass/Fail | Notes |
|-------|-----------|-------|-----------|-------|
| S1 | 1.3.1 Headings hierarchy | A | **PASS** | Proper heading hierarchy maintained |
| S2 | 2.4.1 Bypass blocks | A | **PASS** | Skip links present throughout |
| S3 | 1.1.1 Alt text | A | **PASS** | Flight map and images have alternative text |
 
### Final Checklist Summary
 
**Total Checks:** 17  
**Passing:** 17 (100%)  
**Failing:** 0 (0%)  
**Level A Issues:** 0  
**Level AA Issues:** 0  
 
**Accessibility Level:** WCAG COMPLIANT ✓ 
 
---
 
## Issues Fixed - Detailed Mapping
 
### K1: 2.1.1 All actions keyboard accessible
**Initial Status:** FAIL - Departure date not accessible  
**Fix Applied:** Fixed airport picker and date selector containers to be keyboard accessible with proper Enter key support  
**Final Status:** PASS
 
---
 
### K2: 2.4.7 Focus visible
**Initial Status:** FAIL - Admin export button has black button with black outline  
**Fix Applied:** Updated button styling to have visible focus indicators with sufficient contrast  
**Final Status:** PASS
 
---
 
### K5: Skip links present
**Initial Status:** FAIL - No skip links on any pages  
**Fix Applied:** Added skip links to all pages for jumping to main content  
**Final Status:** PASS
 
---
 
### F1: 3.3.2 Labels present
**Initial Status:** FAIL - Some select inputs have no label  
**Fix Applied:** Added associated labels to all form inputs  
**Final Status:** PASS
 
---
 
### D1: 4.1.3 Status messages
**Initial Status:** FAIL - Select/fail results not announced  
**Fix Applied:** Implemented proper status message announcements for all dynamic content updates  
**Final Status:** PASS
 
---
 
### D2: Live regions work
**Initial Status:** FAIL - Some elements not labelled for live regions  
**Fix Applied:** Added proper ARIA labels to all dynamic elements  
**Final Status:** PASS
 
---
 
### D3: Focus management
**Initial Status:** FAIL - Focus goes behind modal pop-up  
**Fix Applied:** Implemented proper focus trap for modals, ensuring focus stays within dialogue  
**Final Status:** PASS
 
---
 
### V1: 1.4.3 Contrast minimum
**Initial Status:** FAIL - Multiple contrast issues  
**Fix Applied:** Reviewed and adjusted all colour combinations to meet minimum 4.5:1 ratio for text  
**Final Status:** PASS
 
---
 
### V3: 1.4.11 Non-text contrast
**Initial Status:** FAIL - Admin button with poor outline contrast  
**Fix Applied:** Updated button styling with better contrast for focus indicators  
**Final Status:** PASS
 
---
 
### S2: 2.4.1 Bypass blocks
**Initial Status:** FAIL - No skip links present  
**Fix Applied:** Added skip links to all pages (see K5 fix above)  
**Final Status:** PASS