# Fault Lookup

<table>
  <tr>
    <th>ID</th>
    <th>Requirement</th>
    <th>Rational</th>
    <th>Feature<th>
  </tr>
  <tr>
    <td>1.0</td>
    <td>The SW shall had a feature to import a .csv file stored under the project files</td>
    <td>The Diagnostic information is stored in a program that exports via .csv</td>
    <td>Fault Lookup</td>
  </tr>
  <tr>
    <td>1.1</td>
    <td>The SW shall had a feature to to manage multiple .csv files</td>
    <td>Each project has a different .csv diagnostic file and the user will need to switch between</td>
    <td>Fault Lookup</td>
  </tr>
  <tr>
    <td>1.2</td>
    <td>The SW shall provide an option for the user to update the .csv diagnostic file</td>
    <td>Diagnostic information will get updated over time and the information in the tool will need to be updated.</td>
    <td>Fault Lookup</td>
  </tr>
  <tr>
    <td>1.3</td>
    <td>The SW shall read the first row to categorize the data in the file.</td>
    <td>Each program has slightly different information that is stored. The first row contains the header information.</td>
    <td>Fault Lookup</td>
  </tr>
  <tr>
    <td>1.4</td>
    <td>The sw shall allow a user to select the SPN and FMI combination and the SW shall load the information about the fault code.  </td>
    <td>Without this feature the tool is just a large table which is already available in the document repo</td>
    <td>Fault Lookup</td>
  </tr>
  <tr>
    <td>1.5</td>
    <td>The SW shall use the following color scheme: </td>
    <td>Standard colors for tools. </td>
    <td></td>
  </tr>
  <tr>
    <td>1.6</td>
    <td>The SW shall contain a way to decode the diagnostic fault flags, which will be provided in an xml file </td>
    <td>Diagnostic flags are a bitwise number that requires a decoder to know the actual fault flags.</td>
  </tr>
</table>

# Program Aesthetic
<table>
  <tr>
    <th>ID</th>
    <th>Requirement</th>
    <th>Rational</th>
    <th>Feature<th>
  </tr>
    <td>2.0</td>
    <td>The SW shall use the following color scheme: </td>
    <td>Standard colors for tools. </td>
    <td>Program Aesthetic</td>
  </tr>
</table>