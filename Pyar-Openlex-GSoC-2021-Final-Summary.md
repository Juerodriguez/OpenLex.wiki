![](https://camo.githubusercontent.com/26f078b14c4dd3bd8e1c2a12e89b992c8748fe80b0f8b0e190f08b19b8bd6b95/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f7468756d622f382f38352f47536f432d69636f6e2e7376672f31303070782d47536f432d69636f6e2e7376672e706e67)
![](https://avatars0.githubusercontent.com/u/5481605?s=70&v=4)
![](https://avatars0.githubusercontent.com/u/1525981?s=70&v=4)

# GSoC 2021 Final Summary
## Proposed goals
* Email integration and billing to the system. [Issue #12](https://github.com/PyAr/OpenLex/issues/12)
* Develop a trial version in the browser as a tutorial. [Issue #17](https://github.com/PyAr/OpenLex/issues/17)
* Import and export massive data to make it compatible with other systems such as
lexdoctor. [Issue #10](https://github.com/PyAr/OpenLex/issues/10)
* Prepare it for the management of work groups, assignment of roles,
responsibilities, tasks, administration. [Issue #11](https://github.com/PyAr/OpenLex/issues/11)
## Achieved goals
### Week 1 and 2 [Issue #10](https://github.com/PyAr/OpenLex/issues/10)
> * Relate between tables movimiento and agenda, update dashboard/view. [PR #30](https://github.com/PyAr/OpenLex/pull/32)
> * Problem loading tables using csv (Investigation). [Issue #10](https://github.com/PyAr/OpenLex/issues/10)
### Week 3 [Issue #10](https://github.com/PyAr/OpenLex/issues/10), [Issue #11](https://github.com/PyAr/OpenLex/issues/11) and [Issue #53](https://github.com/PyAr/OpenLex/issues/53)
> * Export data from Movimiento table. [PR #36](https://github.com/PyAr/OpenLex/pull/36)
> * Download zip separated folders. [PR #41](https://github.com/PyAr/OpenLex/pull/41)
> * Have a login feature to make easy the tests. [commit on PR #41](https://github.com/PyAr/OpenLex/pull/41/commits/48da55d200abe9474bf692aece4a43c1164efec2)
> * Role admin upload. [PR #40](https://github.com/PyAr/OpenLex/pull/40)
### Week 4 [Issue #47](https://github.com/PyAr/OpenLex/issues/47), [Issue #44](https://github.com/PyAr/OpenLex/issues/44) and [Issue #9](https://github.com/PyAr/OpenLex/issues/9#issuecomment-877175492)
> * Fix issue 47 in calendar view [PR #48](https://github.com/PyAr/OpenLex/pull/48)
> * Fix 44 agenda expediente [PR #57](https://github.com/PyAr/OpenLex/pull/57)
### Week 5 and 6 [Issue #12](https://github.com/PyAr/OpenLex/issues/12)
> * Added reminder by integrating email [PR #59](https://github.com/PyAr/OpenLex/pull/59/commits)
> * Error al colocar servidor de mail inválido al Recuperar Contraseña (Ready to be fixed) [Issue #46](https://github.com/PyAr/OpenLex/issues/46)
### Week 7 and 8 [Issue #17](https://github.com/PyAr/OpenLex/issues/17)
> * Trial version on internet [PR #61](https://github.com/PyAr/OpenLex/pull/61)
### Week 9 [Issue #11](https://github.com/PyAr/OpenLex/issues/11)
> * Auto Assign role admin [PR #62](https://github.com/PyAr/OpenLex/pull/62)
> * Group manager [PR #63](https://github.com/PyAr/OpenLex/pull/63)
> * Share data between user group [PR #64 Incomplete](https://github.com/PyAr/OpenLex/pull/64)
### Week 10 Tests
> * Tests add login fixture and asserts [PR #66](https://github.com/PyAr/OpenLex/pull/66)
> * Tests othertables [PR #67](https://github.com/PyAr/OpenLex/pull/67)
> * Optimization code [PR #65](https://github.com/PyAr/OpenLex/pull/65)
## Brief description of the results
* Email integration and billing to the system.
> To start an email integration to the project, the option of a reminder for the agendas was added, which optionally will be activated to receive email alerts according to the selected options. This functionality was added in the section `cron/check_email.py` to be activated with the Web2py cron.
> > Suggestion for future improvements
> > * Development of a template for the alert message.
* Develop a trial version in the browser as a tutorial.
> For the online test version, it has been enabled in the project in [openlex.pythonanywhere](https://openlex.pythonanywhere.com/Openlex_prueba/default/index), for this, changes were made in the creation of the test databases, a test user was created facilitating its access in the description of the main page and they were loaded data predefined to the same.
> > Suggestion for future improvements
> > * Add a captcha at the beginning for your login so that in this way avoid bot attacks to the website
* Import and export massive data to make it compatible with other systems such as
lexdoctor.
> Studying the system to make it compatible, it has been found that the private app is a closed system which does not have an open source API to make it compatible with other systems, for this reason we have focused on making sure that the application itself can export and import the tables in the different formats, to achieve this has been worked on:
> 1. Verify the correct operation of the integrated export and import functions.
> 2. Develop a function to download the files and writings of the motion table in a massive and organized way in a zip file format.
* Prepare it for the management of work groups, assignment of roles,
responsibilities, tasks, administration.
> It was possible to enable a section where the administrator could manage the groups and users could see the files that are shared between users of the same group, to achieve this objective a series of steps have been carried out that are worth listing them:
The administrator section was enabled.
> 1. Thinking of those users who are not from the IT area, the administrator permission is now assigned by default to the first user of the localhost system.
> 2. The administrator can manage, create and delete the groups allowing with these group work.
> 3. Users can view the files of members of the same group.
> 4. The administrator can load data in tables () whose load function is only enabled with this role.
> > Suggestion for future improvements
> > * Complete an option to view the changes in the files of a group, title of the file, date of modification, user who modifies it and group to which it belongs. [Incomplete development](https://github.com/PyAr/OpenLex/pull/64)

## Summary Work Done
![](https://user-images.githubusercontent.com/73370773/130309291-6e106383-4d51-4f5f-9cb4-5e2eb2bf4a2c.png)
* [Pull Request list](https://github.com/PyAr/OpenLex/pulls?q=is%3Apr+author%3AJuerodriguez+is%3Aclosed+)
* [Last Pull Request, Date 16/08/2021](https://github.com/PyAr/OpenLex/pull/67)
* [commits](https://github.com/PyAr/OpenLex/commits?author=Juerodriguez)
* [Last commit, Date 16/08/2021](https://github.com/PyAr/OpenLex/commit/75fca2bd15c8fb32afcbe4ec64d3ce538ce541d7)



