Current issues discussed (Friday 17th July, 2026)
1. Dual view mode in `IntegrationConfigs` - Table view for normal flows and Editor view for custom changes and mappings. Allow user to save the custom edited mapper directly to the database. 
2. Separate `findOneForView` vs `findOneForIntegration`, this reduces data size sent to TVA and keeps `maxBodyLength` limit in check. 
3. Data Formatters remain out of sync from whatever is added to TVA, since formatter names are hardcoded in spike.