# Agentforce Workflow: Carpool360 Registration System (Auto-Validated)

## Execution Mode: STRICT CONTROLLED WORKFLOW

Rules:
Execute ONLY one step at a time
Deploy after each step
Run validation script immediately after deploy
Do NOT proceed if validation fails
Do NOT commit or push to Git at any stage
Do NOT batch generate future steps
Wait for user action: "Proceed to Step X"

---

## STEP 1: Create Contact Fields

### Action
Use Contact object
Create:
  - Office__c (Picklist)
  - Home_Address__c (Text/Picklist)

### Deploy
Deploy only field changes

### Auto-Validation Script
Query metadata:
  - Confirm fields exist on Contact
  - Validate data types

### Expected Result
Fields visible in Object Manager

### If Failed
Recreate fields
Redeploy
Re-run validation

### Next Action
👉 [Proceed to Step 2]

STOP

---

## STEP 2: Create Apex Controller

### Action
Create class: RegistrationController

### Logic
@AuraEnabled static method
Insert Contact
Duplicate check:
    WHERE Phone OR Email match

IF duplicate:
    THROW "User already exists"

### Deploy
Deploy Apex class

### Auto-Validation Script
Check:
  - Apex compiles
  - Method is accessible
Run test:
    Execute Anonymous:
    Contact c = new Contact(FirstName='Test', LastName='User');
    insert c;

### Expected Result
No errors in logs

### If Failed
Fix syntax / missing fields
Redeploy
Re-run validation

### Next Action
👉 [Proceed to Step 3]

STOP

---

## STEP 3: Generate LWC from Figma

### Action
Use Figma MCP tool
Fetch design from URL [https://www.figma.com/design/jcjU3edmgjmQVkCFsmcZ2J/Registration-Portal?node-id=48-2&m=dev&t=3Q86hCQObuaKuNYr-1]

MANDATORY:
Do NOT ask for design details

### Build UI
Pixel-perfect layout
Exact spacing, typography, colors
SLDS + minimal CSS

### Deploy
Deploy LWC bundle

### Auto-Validation Script
Add component to test page
Check:
  - Component renders
  - No console errors
  - UI structure matches Figma hierarchy

### Expected Result
UI visible and structured correctly

### If Failed
Fix layout / CSS
Redeploy
Revalidate

### Next Action
👉 [Proceed to Step 4]

STOP

---

## STEP 4: Add Client-Side Validation

### Action
Add:
  - Required validation
  - checkValidity()
  - reportValidity()
  - Inline SLDS errors

### Deploy
Deploy updated LWC

### Auto-Validation Script
Simulate:
  - Empty submit → expect errors
  - Invalid input → blocked

### Expected Result
Form prevents invalid submission

### If Failed
Fix validation logic
Redeploy
Revalidate

### Next Action
👉 [Proceed to Step 5]

STOP

---

## STEP 5: Integrate Apex with LWC

### Action
Import Apex method
Pass form data
Handle response

### Behavior
IF success:
    Toast "Registration successful"
    Reset form

IF duplicate:
    Toast error

### Deploy
Deploy updated LWC

### Auto-Validation Script
Run 2 tests:

Test 1:
Submit valid data
Verify Contact created

Test 2:
Submit duplicate data
Verify error toast

### Expected Result
Success + duplicate handling works

### If Failed
Check Apex logs
Verify field mapping
Fix and redeploy

### Next Action
👉 [Proceed to Step 6]

STOP

---

## STEP 6: Final Deployment

### Action
Add LWC to Home Page
Activate page

### Deploy
Save + Activate

### Auto-Validation Script
Open Home Page
Check:
  - Component visible
  - No UI errors

### Expected Result
Component accessible to users

### If Failed
Fix page config
Re-activate

### Next Action
👉 [Proceed to Final Test]

STOP

---

## STEP 7: Final System Test

### Auto-Validation Script

Test Case 1:
Valid submission
Expect:
  - Contact created
  - Success toast
  - Form reset

Test Case 2:
Duplicate submission
Expect:
  - Error toast
  - No record created

### Final Check
No Apex errors
No console errors
Data stored correctly

---

## FINAL INSTRUCTION

Execute step-by-step only
Validate after every deploy
Do NOT continue if validation fails
Do NOT use Git commit or push
Ensure full system works end-to-end
