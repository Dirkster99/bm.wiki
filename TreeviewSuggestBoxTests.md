
<table style="border:1px solid black">
  <tr>
    <th>TestId</th>
    <th>Test Workflow</th>
    <th>Expected Result</th>
  </tr>
  <tr>
<td><b>TestId 001</b></td>
<td><pre>
Breadcrumb
|>|ToDos|>|

SuggestBox
 C:\Users\&lt;user&gt;\Desktop\Todos + Enter
</pre></td>

<td><pre>
Breadcrumb
|>|ToDos|>|
</pre></td>
</tr>
  <tr>
<td><b>TestId 002</b></td>
<td><pre>
Breadcrumb
|>|ToDos|>|

SuggestBox

 C:\Users\&lt;user>\Desktop\Todos + Select Suggestion

 C:\Users\&lt;user>\Desktop\Todos\MyTask Edit + Enter</pre></td>
<td><pre>
Breadcrumb
|>|ToDos|>|MyTask|>|
</pre></td>
  </tr>

</table>
