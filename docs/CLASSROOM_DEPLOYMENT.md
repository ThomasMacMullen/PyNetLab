# Classroom deployment and pilot checklist

## Before the first class (instructor / IT)

- Record the PyNetLab build/version and source commit. Use one consistent build across an assignment.
- Use the [installation guide](INSTALLATION_GUIDE.md) to choose the stable source release or the exact public Windows RC6 x64 evaluation installer. Extract the entire archive when running from source. Test on representative systems. Follow institutional security policy; the RC6 installer is unsigned and may be blocked. Other native evaluation builds are not public release assets.
- Confirm users can launch without administrator privileges on the intended system, can save in their home/Documents folder, and can access the 76 labs, Help > Student workbook and guides.
- Check a lab (02, 68, 74), a trace export, activity report, and save/reopen. Confirm screen size, magnification, keyboard navigation and assistive technology with actual student users.
- Provide an alternative route for students unable to run the application, e.g. instructor-provided traces and a written analysis or a supervised lab machine.
- Distribute a versioned starter project and instructions, due date and evidence rubric. Avoid requiring any student to send real network traffic or disclose real addresses or credentials.

## First-day activity (15–20 minutes)

1. Open Lab 02 from the welcome browser. Save a working copy to a personal folder.
2. Select PC 1 using the console's Run as selector. Enter `ping 192.168.1.11` and inspect the event list.
3. Open OSI / fields, inspect an ARP or IPv4 field and export the filtered timeline CSV.
4. Reopen the saved project. Explain why runtime evidence must be exported separately.
5. Open Lab 72, view the instructions, run Check objectives and repair the address. Verify the score and export the completion report.

## Pilot observation form (instructor, no identifying student data required)

| Item | Outcome / notes |
|---|---|
| Device OS / architecture / build | |
| Launch and lab browser | |
| Size scaling and keyboard navigation | |
| Console/diagnostic evidence availability | |
| Save/reopen, recovery, export | |
| Student instructions understandable | |
| Time to complete first exercise | |
| Observed friction or errors | |
| Workaround / follow-up owner | |

Record only information needed for improving the application. Any formal research with student participants needs separate institutional review and consent as applicable. Do not present this checklist as completed classroom testing.

## File submission example

Use local course-approved submission methods (such as Canvas). Students submit their saved topology JSON, exported evidence CSV or text, and a short written explanation; add completion report when using a scored activity. Do not submit the PyNetLab executable or the entire application archive.

## Build acceptance gates

- Source tests and all three native CI jobs succeed.
- Instructor performs manual smoke tests on a representative deployment machine.
- Workbook tasks and core commands validated against the current simulator.
- Accessibility review and alternative workflow documented; full assistive-technology testing is not yet complete.
- Original source licensing is MIT. Public Windows RC6 distribution is limited to the exact accepted evaluation installer and its version-specific notices and corresponding source. Any later binary or stable native release requires its own distribution review.
