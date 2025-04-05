# Fault Lookup

<table>
  <tr>
    <th>ID</th>
    <th>Requirement</th>
    <th>Rational</th>
  </tr>
  <tr>
    <td>1.0</td>
    <td>The SW shall had a feature to import a .csv file stored under the project files</td>
    <td>The Diagnostic information is stored in a program that exports via .csv</td>
  </tr>
  <tr>
    <td>1.1</td>
    <td>The SW shall had a feature to to manage multiple .csv files</td>
    <td>Each project has a different .csv diagnostic file and the user will need to switch between</td>
  </tr>
  <tr>
    <td>1.2</td>
    <td>The SW shall provide an option for the user to update the .csv diagnostic file</td>
    <td>Diagnostic information will get updated over time and the information in the tool will need to be updated.</td>
  </tr>
  <tr>
    <td>1.3</td>
    <td>The SW shall read the first row to categorize the data in the file.</td>
    <td>Each program has slightly different information that is stored. The first row contains the header information.</td>
  </tr>
  <tr>
    <td>1.4</td>
    <td>The SW shall allow a user to select the SPN and FMI combination and the SW shall load the information about the fault code.  </td>
    <td>Without this feature the tool is just a large table which is already available in the document repository.</td>
  </tr>
  <tr>
    <td>1.5</td>
    <td>The SW shall allow for arranging of the information imported from the .csv file</td>
    <td>Since the information is unique. allowing the user to arrange the information will allow for users to customize what information they need forthe role. </td>
  </tr>
  <tr>
    <td>1.6</td>
    <td>The SW shall allow for arranging of the information imported from the .csv file</td>
    <td></td>
  </tr>
</table>

# Degraded Mode Decoder
<table>
  <tr>
    <th>ID</th>
    <th>Requirement</th>
    <th>Rational</th>
  </tr>
  <tr>
    <td>2.0</td>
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
  </tr>
  <tr>
    <td>3.0</td>
    <td>The SW shall use the following color scheme: </td>
    <td>Standard colors for tools. </td>
  </tr>
  </tr>
    <td>3.1</td>
    <td>The SW shall shall have a footer that can contain the following information:
      <ul>
        <li>Logo </li>
        <li>Version</li>
        <li>Creation Date of the .csv</li>
      </ul>
    </td>
    <td>Helps the user know how up to date their configuration is. </td>
  </tr>
  <tr>
    <td>3.2</td>
    <td>The SW shall allow for easy switching between each Fault Code list</td>
    <td>The tool will have multiple lists and will need to allow the user to switch between.</td>
  </tr>
</table>

