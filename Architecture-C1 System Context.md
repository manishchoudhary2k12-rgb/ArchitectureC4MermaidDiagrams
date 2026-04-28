```mermaid
C4Context
  title System Context (Level 1): MedInfo AI Copilot

  Person(msl, "Medical Science Liaison", "Field team member capturing KOL insights.")
  Person(pharmd, "MedInfo Specialist", "Reviews and approves AI-generated drafts.")
  
  System(medinfo_sys, "MedInfo AI Copilot", "Platform that drafts compliant responses and extracts structured insights from field notes.")
  
  System_Ext(crm, "Veeva CRM", "External system of record for customer data.")
  System_Ext(veeva_vault, "Veeva Vault PromoMats", "Source of approved Medical/Legal/Regulatory (MLR) documents.")

  Rel(msl, medinfo_sys, "Submits unstructured notes to")
  Rel(medinfo_sys, pharmd, "Sends drafted response for approval to")
  Rel(medinfo_sys, crm, "Syncs structured metadata & insights to")
  Rel(medinfo_sys, veeva_vault, "Reads approved source documents from")