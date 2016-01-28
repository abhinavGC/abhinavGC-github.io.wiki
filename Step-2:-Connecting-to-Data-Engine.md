<p>In the previous step, you created a basic Windows Forms application and added FlexPivotPage control to it. In this step, you begin with connecting the
FlexPivotPage control to&nbsp;<a href="C1.Win.FlexPivot.4~C1.DataEngine_namespace.html">C1DataEngine</a>.</p>

<p>To connect the FlexPivotPage control to&nbsp;<a href="C1.Win.FlexPivot.4~C1.DataEngine_namespace.html">C1DataEngine</a>, perform the following
steps.&nbsp;</p>

<ol>
    <li>Switch to the code view&nbsp;i.e. Form1.cs and initialize the C1DataEngine using the following code within the form's constructor.

        <innovasys:widget layout="block" type="Tab Strip">
            <innovasys:widgetproperty layout="block" name="Content">
                <innovasys:widget layout="block" type="Colorized Example Code From File (Tab Style)">
                    <innovasys:widgetproperty layout="block" name="Content">Type your example code here. It will be automatically colorized when you switch to
                    Preview or build the help system.</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Title">Visual Basic</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="LanguageName">VB</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Filename">
                    Projects\FlexPivotDataEngine_VB\FlexPivotDataEngine_VB\Form1.vb</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Region">InitializeDataEngine</innovasys:widgetproperty>
                </innovasys:widget>

                <innovasys:widget layout="block" type="Colorized Example Code From File (Tab Style)">
                    <innovasys:widgetproperty layout="block" name="Content">Type your example code here. It will be automatically colorized when you switch to
                    Preview or build the help system.</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Title">C#</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="LanguageName">CS</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Filename">
                    Projects\FlexPivot_DataEngineQuickStart\FlexPivot_DataEngineQuickStart\Form1.cs</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Region">InitializeDataEngine</innovasys:widgetproperty>
                </innovasys:widget>
            </innovasys:widgetproperty>
        </innovasys:widget>
    </li>

    <li>Initialize full path to the folder where the DataEngine stores data in files, and an SQL connection above the Form's constructor using the following
    code.

        <innovasys:widget layout="block" type="Tab Strip">
            <innovasys:widgetproperty layout="block" name="Content">
                <innovasys:widget layout="block" type="Colorized Example Code From File (Tab Style)">
                    <innovasys:widgetproperty layout="block" name="Content">Type your example code here. It will be automatically colorized when you switch to
                    Preview or build the help system.</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Title">Visual Basic</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="LanguageName">VB</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Filename">
                    Projects\FlexPivotDataEngine_VB\FlexPivotDataEngine_VB\Form1.vb</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Region">InitializePathandConnection</innovasys:widgetproperty>
                </innovasys:widget>

                <innovasys:widget layout="block" type="Colorized Example Code From File (Tab Style)">
                    <innovasys:widgetproperty layout="block" name="Content">Type your example code here. It will be automatically colorized when you switch to
                    Preview or build the help system.</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Title">C#</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="LanguageName">CS</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Filename">
                    Projects\FlexPivot_DataEngineQuickStart\FlexPivot_DataEngineQuickStart\Form1.cs</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Region">InitializePathandConnection</innovasys:widgetproperty>
                </innovasys:widget>
            </innovasys:widgetproperty>
        </innovasys:widget>

        <p>Initially, the DataEngine is empty but it automatically fills with files as and when the data is added to it.</p>
    </li>

    <li>Initialize a standard connection string to the database file being used.

        <innovasys:widget layout="block" type="Tab Strip">
            <innovasys:widgetproperty layout="block" name="Content">
                <innovasys:widget layout="block" type="Colorized Example Code From File (Tab Style)">
                    <innovasys:widgetproperty layout="block" name="Content">Type your example code here. It will be automatically colorized when you switch to
                    Preview or build the help system.</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Title">Visual Basic</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="LanguageName">VB</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Filename">
                    Projects\FlexPivotDataEngine_VB\FlexPivotDataEngine_VB\Form1.vb</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Region">InitializeConnectionString</innovasys:widgetproperty>
                </innovasys:widget>

                <innovasys:widget layout="block" type="Colorized Example Code From File (Tab Style)">
                    <innovasys:widgetproperty layout="block" name="Content">Type your example code here. It will be automatically colorized when you switch to
                    Preview or build the help system.</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Title">C#</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="LanguageName">CS</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Filename">
                    Projects\FlexPivot_DataEngineQuickStart\FlexPivot_DataEngineQuickStart\Form1.cs</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Region">InitializeConnectionString</innovasys:widgetproperty>
                </innovasys:widget>
            </innovasys:widgetproperty>
        </innovasys:widget>
    </li>

    <li>Switch to the Design&nbsp;view&nbsp;and subscribe <strong>Form1_Load</strong> event from the <strong>Properties</strong> window.&nbsp;</li>

    <li>Add the following code to the event handler created for <strong>Form1_Load</strong> event in the code view.&nbsp;&nbsp;

        <innovasys:widget layout="block" type="Tab Strip">
            <innovasys:widgetproperty layout="block" name="Content">
                <innovasys:widget layout="block" type="Colorized Example Code From File (Tab Style)">
                    <innovasys:widgetproperty layout="block" name="Content">Type your example code here. It will be automatically colorized when you switch to
                    Preview or build the help system.</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Title">Visual Basic</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="LanguageName">VB</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Filename">
                    Projects\FlexPivotDataEngine_VB\FlexPivotDataEngine_VB\Form1.vb</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Region">FormLoadEvent</innovasys:widgetproperty>
                </innovasys:widget>

                <innovasys:widget layout="block" type="Colorized Example Code From File (Tab Style)">
                    <innovasys:widgetproperty layout="block" name="Content">Type your example code here. It will be automatically colorized when you switch to
                    Preview or build the help system.</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Title">C#</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="LanguageName">CS</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Filename">
                    Projects\FlexPivot_DataEngineQuickStart\FlexPivot_DataEngineQuickStart\Form1.cs</innovasys:widgetproperty>

                    <innovasys:widgetproperty layout="inline" name="Region">FormLoadEvent</innovasys:widgetproperty>
                </innovasys:widget>
            </innovasys:widgetproperty>
        </innovasys:widget>
    </li>
</ol>

<p>With this, you have successfully connected&nbsp;the FlexPivotPage control to&nbsp;the DataEngine.&nbsp;</p>