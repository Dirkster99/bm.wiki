# Solution Dependencies

This section shows the technical solution overview on the project.
The solution contains the assemblies and dependencies as shown in the UML deployment graph

![Dependencies](https://raw.githubusercontent.com/Dirkster99/Docu/master/bm/Dependencies.uml.png)

There are 2 Demo projects:
- [GenericDemo](../blob/master/Demos/GenericDemo) and
- [ThemedDemo](../blob/master/Demos/ThemedDemo)

The [BreadCrumbTestLib](../blob/master/Demos/BreadcrumbTestLib/) project is a library that implements demo aspects (such as ViewModel class definitions) that are used in both of the above demo programs.
The dependencies in this solution adhere to the pattern described in this
[Code Project article](https://www.codeproject.com/Articles/1236588/File-System-Controls-in-WPF-Version-III#ReferenceThemeLib) on WPF control design patterns (using a different demo application).

The [BmLib](../blob/master/BmLib/) project implements the control (view aspect) that is shown in the UI when the demo applications show the Modern UI Breadcrumb control.