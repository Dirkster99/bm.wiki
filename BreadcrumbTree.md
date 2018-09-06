- [BreadcrumbTree.xaml](../blob/master/BmLib/Controls/Breadcrumbs/BreadcrumbTree.xaml)/[BreadcrumbTree.xaml.cs](../blob/master/BmLib/Controls/Breadcrumbs/BreadcrumbTree.xaml.cs)

The *BreadcrumbTree* control inherits from the standard .Net <a href="https://docs.microsoft.com/en-us/dotnet/framework/wpf/controls/treeview-overview">TreeView</a> control. It is used to display the path items in the Breadcrumb control. 

This implementation approach supports the usage of a <a href="https://docs.microsoft.com/en-us/dotnet/api/system.windows.hierarchicaldatatemplate">HierarchicalDataTemplate</a> which is commonly used in WPF to template and display tree structured data items. Each data item in turn is displayed with the definition of a [BreadcrumbItem](BreadcrumbItem) control.

# Dependency Properties

| Name (Type)                             | Description   |
| --------------------------------------- | ------------- |
| MenuItemTemplateProperty (DataTemplate) | TBD           |

# Screenshot
![](https://raw.githubusercontent.com/Dirkster99/Docu/master/bm/BreadcrumbTree_Control.png)