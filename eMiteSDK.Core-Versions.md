**Please Note:** There is a major breaking change in the eMite platform between v6.0.2 (Latest stable) and v7.0.0 (Trunk - Pre-release). Because of this there are two versions of the nuget package targeting the different versions. Below are the general guide<br /><br />

* v1.0.0 - Targets eMite Version 6.0.2 (Current latest stable release of eMite). 
* v2.0.0 - Targets eMite Versions 7.0.0 upwards (Latest pre-release of eMite and future releases). <br /><br />

**Note:** Sometimes you might need to **uninstall eMiteSDK.Core nuget and all of it dependencies** to install a new version of the package.

Below is the release notes of all the eMite SDK packages. The latest versions are marked with a blue circle. <br /><br />

<table width="100%" border="1" cellspacing="2" cellpadding="5">
  <tbody>
    <tr bgcolor="#4696A7">
      <td><strong>Latest</strong></td>
      <td><strong>Release Date </strong></td>
      <td><strong>eMite SDK Version </strong></td>
      <td><strong>Target eMite Version </strong></td>
      <td><strong>Equivalent Version </strong></td>
      <td><strong>Release Notes </strong></td>
    </tr>
<tr>
      <td>&#x1F535;</td>
      <td>09/08/2018</td>
      <td>2.1.0-eMite700-rc </td>
      <td>7.0.0 </td>
      <td>1.2.0</td>
      <td><ul>
      		<li>
            Feature - BM_AdapterCommand business module added to the Messaging api to allow clients to easily implement a dashboard to adapter real time command handling.			
            </li>
            <li>
Update - Dependency update to allowed RestSharp nuget to be >= v105.2.3 as Pure Cloud API requires v106.3.1 (a newer version)
            </li>
      	  </ul>
      </td>
    </tr>
    <tr>
      <td></td>
      <td>06/08/2018</td>
      <td>2.0.1-eMite700-rc </td>
      <td>7.0.0 </td>
      <td>1.1.2 </td>
      <td><ul>
      		<li>
            Fix messaging api to use Microsoft.AspNet.SignalR.Client v2.2.2
            </li>
      	  </ul>
      </td>
    </tr>
    <tr>
      <td></td>
      <td>05/08/2018 </td>
      <td>2.0.0-eMite700-rc </td>
      <td>7.0.0 </td>
      <td>1.1.0</td>
      <td><ul>
      		<li>
            Removed Sqlite Dependency
          </li>
            <li>
            Initial pre-release for eMite 7.0.0
            </li>
      	  </ul>
      </td>
    </tr>
<tr>
      <td>&#x1F535;</td>
      <td>09/08/2018</td>
      <td>1.2.0 </td>
      <td>6.0.2 </td>
      <td>2.1.0-eMite700-rc</td>
      <td><ul>
      		<li>
            Feature - BM_AdapterCommand business module added to the Messaging api to allow clients to easily implement a dashboard to adapter real time command handling.			
            </li>
            <li>
Update - Dependency update to allowed RestSharp nuget to be >= v105.2.3 as Pure Cloud API requires v106.3.1 (a newer version)
            </li>
      	  </ul>
      </td>
    </tr>
<tr>
      <td></td>
     <td>08/08/2018 </td>
      <td> 1.1.2</td>
      <td>6.0.0 </td>
      <td>2.0.1-eMite700-rc</td>
      <td><ul>
      		<li>
            Updated nuget dependency to use Nest & ElasticSearch v5.2.0 for eMite version 6.0.2.
            </li>
      	  </ul>
      </td>
    </tr>
    <tr>
    <tr>
      <td></td>
     <td>06/08/2018 </td>
      <td> 1.1.1</td>
      <td>6.0.0 </td>
      <td>2.0.1-eMite700-rc</td>
      <td><ul>
      		<li>
            Fix messaging api to use Microsoft.AspNet.SignalR.Client v2.2.2
            </li>
      	  </ul>
      </td>
    </tr>
    <tr>
      <td></td>
      <td>05/08/2018 </td>
      <td> 1.1.0</td>
      <td> 6.0.0</td>
      <td> 2.0.0-eMite700-rc</td>
      <td><ul>
        <li> Removed Sqlite Dependency</li>
        <li> Initial pre-release for eMite 6.0.2</li>
      </ul>
      </td>
    </tr>
  </tbody>
</table>