# Release acceptance checklist

Automated: `npm test` runs the 23 checked-in tests, including the Node DOM controller smoke tests. The adapter does not render CSS, native dialogs or browser-native input behavior.

Manual (not yet verified):

- [ ] Open the app in current Edge and Chrome. Confirm sample dashboard, dark mode, layout at desktop and mobile widths, and no console errors.
- [ ] Add, edit, delete, reopen and complete each item type. Test weekly, monthly and yearly recurring items.
- [ ] Add tasks with identical titles, different dates and categories. Search and filter them.
- [ ] Navigate calendar months, select a day, add an appointment, export to ICS and import it into a test calendar (without sensitive data).
- [ ] Add subscriptions in GBP and SAR; check independent totals.
- [ ] Create a goal and increment it until complete, then reopen it.
- [ ] Export a backup; reload browser and confirm persistence; start fresh, then restore the backup. Try an invalid backup.
- [ ] Check keyboard modal focus, escape and tab order, date controls, labels and CSV download.
- [ ] Test that a private browsing session or blocked storage displays the expected warning; verify a backup can still be exported.
