# ngWidgets
A collection of reusable UI widgets for AngularJS developers.

## Usage
```html
<html ng-app="myApp">
    <head>
        <!-- load the ngWidgets CSS here -->
        <link rel="stylesheet" href="ngWidgets.min.css" />
    </head>
    <body>
        <!-- load the ngWidgets Javascript AFTER AngularJS -->
        <script src="ngWidgets.min.js"></script>
    </body>
</html>
```


### ngwRepeat
Inspired by the [AngularJS ngRepeat directive](https://docs.angularjs.org/api/ng/directive/ngRepeat), this directive instantiates a template once per item from a supplied model.

```html
<table>
    <tr ngw-repeat="node in model">
        <td>{{node.$label}}</td>
    </tr>
</table>
```

It assumes the supplied model represents hierachical data having a ``children`` property for each node as an array of children nodes. For example:

```javascript
$scope.model = {
    children: [{
        label: 'A',
        children: [{
            label: 'B',
            children: []
        }, {
            label: 'C'
        }]
    }]
}
```
It traverses the whole hierarchy using a _depth-first_ traversal algorithm and, for each visit, it transcludes the element on which the directive itself is matched. The cloned element is linked to a new sibling scope which holds the current _"pimped"_ node.

#### Attributes
This directive accepts the following attributes:

* ``children``  
  the property name of the children array (default is _"children"_)
* ``label``  
  the property name of the label being returned as the ``$label`` property when accessed on the _"pimped"_ node (default is _"label"_)

Following is an example:

```html
<table class="table table-tree">
    <tr ngw-repeat="node in lignum" children="natus" label="nomen">
        <td>{{node.$label}}</td>
    </tr>
</table>
```

```javascript
$scope.lignum = {
    natus: [
        {   nomen: 'A',
            natus: [
                {   nomen: 'B' },
                {   nomen: 'C' }
]}]}
```

#### Model pimping
This directive _"pimps"_ (enriches) the supplied hierarchical data model with additional methods (all prefixed with ``$``).
Methods pimped on the model are:
* ``$selected`` - Return the selected node.
* ``$expand()`` - Make all folder nodes open.
* ``$collapse()`` - Make all folder nodes close.
* ``$highlight()`` - Highlight those nodes whose label contains the supplied text and return an array of them.
* ``$scrollTo()`` - Scroll to the supplied node on screen.

Methods pimped on each single node are:

* Queries
  * ``$level`` - Return the level of this node.
  * ``$parent`` - Return the parent of this node.
  * ``$isRoot`` - Return true if this node is the root node (false otherwise).
  * ``$path`` - Return the path (as an array of nodes) of this node from top to bottom.
  * ``$isFolder`` - Return true if this node is a folder (intermediate) node (false otherwise).
  * ``$isOpen`` - Return true if this node is open (false otherwise).
  * ``$isSelected`` - Return true if this node is selected (false otherwise).
* Actions
  * ``$toggle()`` - Make this node open if it's currently close or viceversa
  * ``$select()`` - Make this node the selected one (so that it will be returned as result of ``model.$selected``)
  

Following is a complete example:

```html
<table class="table table-tree">
  <tr ngw:repeat="node in lignum" children="natus" label="nomen">
    <th class="clickable" ng-click="node.$select()">$select()</th>
    <td class="indent">{{node.$label}}</td>
    <td>{{node.$parent.$label}}</td>
    <td>{{node.$isRoot}}</td>
    <td>{{node.$level}}</td>
    <td><span ng-repeat="p in node.$path">/{{p.$label}}</span></td>
    <td>{{node.$isFolder}}</td>
    <td>{{node.$isOpen}}</td>
    <td>{{node.$isSelected()}}</td>
  </tr>
</table>
<p>Selected node is: {{lignum.$selected}}</p>
```

```javascript
$scope.lignum = {
    natus: [
        {   nomen: 'A',
            natus: [
                {   nomen: 'B' },
                {   nomen: 'C' }
]}]}
};
```

### ngwTableTree
Built on top of the above __ngwRepeat__ directive, this directive will display a table tree representation from a supplied data model. A table tree representation is a table having a browsable tree in its first column.

```html
<ngw:table-tree model="model"></ngw:table-tree>
```

This directive assumes that the provided model object represents hierachical data having:

* a ``headers`` property as an array of table header names,

and on each of its nodes:

* a ``label`` property as the text to be displayed on the tree nodes,
* and  a ``children`` property as the array of child nodes, 
* and  a ``data`` property as the array of values to be displayed in the table cells.

 
For example:

```javascript
$scope.model = {
    headers: ['name', 'surname', 'dob'],
    children: [
        {   label: 'A', data: ['Arthur', 'Doyle', '2014-12-31']},
            children: [
                {   label: 'B', data: ['John', 'Brown', '1970-01-01']},
                {   label: 'C', data: ['Mister', 'X', null]}
]}]}
```







