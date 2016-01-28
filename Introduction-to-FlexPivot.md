<p><strong>FlexPivot&nbsp;</strong>is designed as an online analytical processing tool. This product is a set of technologies that enable dynamic visualization
and analysis of data.</p>

<p>Typical analytical processing tools include <strong>OLAP cubes</strong> and pivot tables such as the ones provided by Microsoft Excel. These tools take
large set of data and summarize it by grouping records based on a set of criteria. For example, an OLAP cube might summarize sales data by grouping it on the
basis of product, region and period. In this case, each grid cell would display the total sales for a particular product, in a particular region, and for a
specific period. This cell would normally represent data from several records in the original data source.</p>

<p>Data analysis and processing tools allow users to redefine grouping criteria dynamically (online). This makes it easy&nbsp;to perform ad-hoc data analysis
and discover hidden patterns.</p>

<p>For example, consider the following table:</p>

<p>&nbsp;</p>

<table cellspacing="0" cellpadding="0" border="1">
    <tbody>
        <tr>
            <td valign="top" width="84">
                <p><b>Date</b></p>
            </td>

            <td valign="top" width="84">
                <p><b>Product</b></p>
            </td>

            <td valign="top" width="66">
                <p><b>Region</b></p>
            </td>

            <td valign="top" width="66">
                <p><b>Sales</b></p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Oct 2015</p>
            </td>

            <td valign="top" width="84">
                <p>Product A</p>
            </td>

            <td valign="top" width="66">
                <p>North</p>
            </td>

            <td valign="top" width="66">
                <p>12</p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Oct 2015</p>
            </td>

            <td valign="top" width="84">
                <p>Product B</p>
            </td>

            <td valign="top" width="66">
                <p>North</p>
            </td>

            <td valign="top" width="66">
                <p>15</p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Oct 2015</p>
            </td>

            <td valign="top" width="84">
                <p>Product C</p>
            </td>

            <td valign="top" width="66">
                <p>South</p>
            </td>

            <td valign="top" width="66">
                <p>4</p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Oct 2015</p>
            </td>

            <td valign="top" width="84">
                <p>Product A</p>
            </td>

            <td valign="top" width="66">
                <p>South</p>
            </td>

            <td valign="top" width="66">
                <p>3</p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Nov 2015</p>
            </td>

            <td valign="top" width="84">
                <p>Product A</p>
            </td>

            <td valign="top" width="66">
                <p>South</p>
            </td>

            <td valign="top" width="66">
                <p>6</p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Nov 2015</p>
            </td>

            <td valign="top" width="84">
                <p>Product C</p>
            </td>

            <td valign="top" width="66">
                <p>North</p>
            </td>

            <td valign="top" width="66">
                <p>8</p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Nov 2015</p>
            </td>

            <td valign="top" width="84">
                <p>Product A</p>
            </td>

            <td valign="top" width="66">
                <p>North</p>
            </td>

            <td valign="top" width="66">
                <p>10</p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Nov 2015</p>
            </td>

            <td valign="top" width="84">
                <p>Product B</p>
            </td>

            <td valign="top" width="66">
                <p>North</p>
            </td>

            <td valign="top" width="66">
                <p>3</p>
            </td>
        </tr>
    </tbody>
</table>

<p>&nbsp;</p>

<p>Now suppose you were asked to analyze this data and answer questions such as:</p>

<ul>
    <li>Are sales going up or down?</li>

    <li>Which products are most important to the company?</li>

    <li>Which products are most popular in each region?</li>
</ul>

<p>In order to answer these simple questions, you would have to summarize the data to obtain tables such as these:</p>

<p><b>Sales by Date and by Product</b></p>

<table cellspacing="0" cellpadding="0" border="1">
    <tbody>
        <tr>
            <td valign="top" width="84">
                <p><b>Date</b></p>
            </td>

            <td valign="top" width="84">
                <p><b>Product A</b></p>
            </td>

            <td valign="top" width="96">
                <p><b>Product B</b></p>
            </td>

            <td valign="top" width="78">
                <p><b>Product C</b></p>
            </td>

            <td valign="top" width="54">
                <p><b>Total</b></p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Oct 2007</p>
            </td>

            <td valign="top" width="84">
                <p>15</p>
            </td>

            <td valign="top" width="96">
                <p>15</p>
            </td>

            <td valign="top" width="78">
                <p>4</p>
            </td>

            <td valign="top" width="54">
                <p>34</p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Nov 2007</p>
            </td>

            <td valign="top" width="84">
                <p>16</p>
            </td>

            <td valign="top" width="96">
                <p>3</p>
            </td>

            <td valign="top" width="78">
                <p>8</p>
            </td>

            <td valign="top" width="54">
                <p>27</p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p><b>Total</b></p>
            </td>

            <td valign="top" width="84">
                <p><b>31</b></p>
            </td>

            <td valign="top" width="96">
                <p><b>18</b></p>
            </td>

            <td valign="top" width="78">
                <p><b>12</b></p>
            </td>

            <td valign="top" width="54">
                <p><b>61</b></p>
            </td>
        </tr>
    </tbody>
</table>

<p>&nbsp;</p>

<p><b>Sales by Product and by Region</b></p>

<table cellspacing="0" cellpadding="0" border="1">
    <tbody>
        <tr>
            <td valign="top" width="84">
                <p><b>Product</b></p>
            </td>

            <td valign="top" width="84">
                <p><b>North</b></p>
            </td>

            <td valign="top" width="95">
                <p><b>South</b></p>
            </td>

            <td valign="top" width="73">
                <p><b>Total</b></p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Product A</p>
            </td>

            <td valign="top" width="84">
                <p>22</p>
            </td>

            <td valign="top" width="95">
                <p>9</p>
            </td>

            <td valign="top" width="73">
                <p>31</p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Product B</p>
            </td>

            <td valign="top" width="84">
                <p>18</p>
            </td>

            <td valign="top" width="95">
                <p>&nbsp;</p>
            </td>

            <td valign="top" width="73">
                <p>18</p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p>Product C</p>
            </td>

            <td valign="top" width="84">
                <p>8</p>
            </td>

            <td valign="top" width="95">
                <p>4</p>
            </td>

            <td valign="top" width="73">
                <p>12</p>
            </td>
        </tr>

        <tr>
            <td valign="top" width="84">
                <p><b>Total</b></p>
            </td>

            <td valign="top" width="84">
                <p><b>48</b></p>
            </td>

            <td valign="top" width="95">
                <p><b>13</b></p>
            </td>

            <td valign="top" width="73">
                <p><b>61</b></p>
            </td>
        </tr>
    </tbody>
</table>

<p>&nbsp;</p>

<p>Each cell in the summary tables represents several records in the original data source, where one or more values fields are summarized (sum of sales in this
case) and categorized on the basis of other fields (date, product, or region in this case).</p>

<p>This can be done easily in a spreadsheet, but the work is tedious, repetitive, and error-prone. Even if you write a custom application to summarize the
data, probably you spend a lot of time maintaining it to add new views, and users&nbsp;might get&nbsp;constrained in their analyses to the views implemented by
you.</p>

<p>FlexPivot allows users to define the views they want in an interactive, and ad-hoc fashion. They can use pre-defined views or create and save new ones. Any
changes to the underlying data are reflected automatically in the views, and users can create and share reports showing these views. In short,&nbsp;FlexPivot
control&nbsp;provides flexible and efficient data analysis.</p>