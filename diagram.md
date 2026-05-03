<mxfile host="app.diagrams.net">
  <diagram name="Azure Email Processing Architecture">
    <mxGraphModel dx="1600" dy="1000" grid="1" gridSize="10" guides="1" connect="1" arrows="1">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>

        <!-- Storage -->
        <mxCell id="storage" value="Email Storage (.eml)&#xa;Azure Blob Storage" style="shape=cylinder;whiteSpace=wrap;html=1;fillColor=#dae8fc;" vertex="1" parent="1">
          <mxGeometry x="40" y="260" width="220" height="80" as="geometry"/>
        </mxCell>

        <!-- Trigger -->
        <mxCell id="trigger" value="Event Trigger&#xa;Azure Event Grid / Azure Functions" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#fff2cc;" vertex="1" parent="1">
          <mxGeometry x="300" y="260" width="240" height="90" as="geometry"/>
        </mxCell>

        <!-- Pipeline -->
        <mxCell id="pipeline" value="Pipeline / Orchestrator&#xa;Azure Data Factory / Logic Apps" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;" vertex="1" parent="1">
          <mxGeometry x="580" y="250" width="260" height="100" as="geometry"/>
        </mxCell>

        <!-- Key Vault -->
        <mxCell id="kv" value="Azure Key Vault&#xa;(API Key Storage)" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#e1d5e7;" vertex="1" parent="1">
          <mxGeometry x="580" y="120" width="220" height="70" as="geometry"/>
        </mxCell>

        <!-- API -->
        <mxCell id="api" value="FastAPI Endpoint&#xa;(Azure App Service / AKS)" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f8cecc;" vertex="1" parent="1">
          <mxGeometry x="880" y="260" width="240" height="90" as="geometry"/>
        </mxCell>

        <!-- Auth -->
        <mxCell id="auth" value="API Key Authentication" style="diamond;whiteSpace=wrap;html=1;fillColor=#e1d5e7;" vertex="1" parent="1">
          <mxGeometry x="1160" y="250" width="180" height="100" as="geometry"/>
        </mxCell>

        <!-- Unauthorized -->
        <mxCell id="unauth" value="401 Unauthorized" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f8cecc;" vertex="1" parent="1">
          <mxGeometry x="1380" y="180" width="180" height="60" as="geometry"/>
        </mxCell>

        <!-- Processing -->
        <mxCell id="process" value="Read Email Content" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="1">
          <mxGeometry x="1380" y="300" width="180" height="60" as="geometry"/>
        </mxCell>

        <!-- AI -->
        <mxCell id="ai" value="AI Processing&#xa;Azure OpenAI / Cognitive Services" style="swimlane;whiteSpace=wrap;html=1;fillColor=#ffffff;" vertex="1" parent="1">
          <mxGeometry x="1600" y="200" width="300" height="260" as="geometry"/>
        </mxCell>

        <mxCell id="summary" value="Generate Summary" style="rounded=1;" vertex="1" parent="ai">
          <mxGeometry x="20" y="20" width="240" height="40" as="geometry"/>
        </mxCell>

        <mxCell id="entity" value="Entity Extraction" style="rounded=1;" vertex="1" parent="ai">
          <mxGeometry x="20" y="80" width="240" height="40" as="geometry"/>
        </mxCell>

        <mxCell id="priority" value="Priority Labelling" style="rounded=1;" vertex="1" parent="ai">
          <mxGeometry x="20" y="140" width="240" height="40" as="geometry"/>
        </mxCell>

        <!-- Output -->
        <mxCell id="output" value="Report / HTML Output&#xa;Blob Storage / Database" style="shape=document;whiteSpace=wrap;html=1;fillColor=#ffe6cc;" vertex="1" parent="1">
          <mxGeometry x="1940" y="260" width="240" height="100" as="geometry"/>
        </mxCell>

        <!-- Connections -->
        <mxCell edge="1" parent="1" source="storage" target="trigger" style="endArrow=block;endFill=1;strokeWidth=2;"/>
        <mxCell edge="1" parent="1" source="trigger" target="pipeline" style="endArrow=block;endFill=1;strokeWidth=2;"/>
        <mxCell edge="1" parent="1" source="pipeline" target="api" style="endArrow=block;endFill=1;strokeWidth=2;"/>
        <mxCell edge="1" parent="1" source="kv" target="pipeline" style="endArrow=block;endFill=1;strokeWidth=2;dashed=1;"/>
        <mxCell edge="1" parent="1" source="api" target="auth" style="endArrow=block;endFill=1;strokeWidth=2;"/>
        <mxCell edge="1" parent="1" source="auth" target="process" style="endArrow=block;endFill=1;strokeWidth=2;"/>
        <mxCell edge="1" parent="1" source="auth" target="unauth" style="endArrow=block;endFill=1;strokeWidth=2;dashed=1;"/>
        <mxCell edge="1" parent="1" source="process" target="ai" style="endArrow=block;endFill=1;strokeWidth=2;"/>
        <mxCell edge="1" parent="1" source="ai" target="output" style="endArrow=block;endFill=1;strokeWidth=2;"/>

      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
--------------------
<mxfile host="app.diagrams.net">
  <diagram name="Email Processing User Flow">
    <mxGraphModel dx="1400" dy="900" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1">
      <root>
        <mxCell id="0"/>
        <mxCell id="1" parent="0"/>

        <!-- Step 1 -->
        <mxCell id="folder" value="1. New Email (.eml) added to Folder" style="shape=folder;whiteSpace=wrap;html=1;fillColor=#dae8fc;" vertex="1" parent="1">
          <mxGeometry x="40" y="250" width="200" height="80" as="geometry"/>
        </mxCell>

        <!-- Step 2 -->
        <mxCell id="trigger" value="2. Folder Watcher / Pipeline Trigger" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#fff2cc;" vertex="1" parent="1">
          <mxGeometry x="260" y="250" width="220" height="80" as="geometry"/>
        </mxCell>

        <!-- Step 3 -->
        <mxCell id="pipeline" value="3. Pipeline calls REST API&#xa;with API Key (Env / Azure Key Vault)" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;" vertex="1" parent="1">
          <mxGeometry x="520" y="250" width="260" height="100" as="geometry"/>
        </mxCell>

        <!-- FastAPI -->
        <mxCell id="api" value="FastAPI Endpoint" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f8cecc;" vertex="1" parent="1">
          <mxGeometry x="820" y="250" width="200" height="80" as="geometry"/>
        </mxCell>

        <!-- Auth -->
        <mxCell id="auth" value="4. API Key Authentication&#xa;Validate Key" style="diamond;whiteSpace=wrap;html=1;fillColor=#e1d5e7;" vertex="1" parent="1">
          <mxGeometry x="1060" y="240" width="180" height="100" as="geometry"/>
        </mxCell>

        <!-- Unauthorized -->
        <mxCell id="unauth" value="Invalid Key → 401 Unauthorized" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f8cecc;" vertex="1" parent="1">
          <mxGeometry x="1260" y="180" width="200" height="60" as="geometry"/>
        </mxCell>

        <!-- Processing -->
        <mxCell id="process" value="5. Read Email Content" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="1">
          <mxGeometry x="1260" y="280" width="200" height="60" as="geometry"/>
        </mxCell>

        <!-- AI Processing -->
        <mxCell id="ai" value="6. Analyze Email (LLM / API)" style="swimlane;whiteSpace=wrap;html=1;fillColor=#ffffff;" vertex="1" parent="1">
          <mxGeometry x="1500" y="200" width="260" height="260" as="geometry"/>
        </mxCell>

        <mxCell id="summary" value="7. Generate Summary" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="ai">
          <mxGeometry x="20" y="20" width="200" height="40" as="geometry"/>
        </mxCell>

        <mxCell id="entity" value="8. Entity Extraction" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="ai">
          <mxGeometry x="20" y="80" width="200" height="40" as="geometry"/>
        </mxCell>

        <mxCell id="priority" value="9. Priority Labelling" style="rounded=1;whiteSpace=wrap;html=1;" vertex="1" parent="ai">
          <mxGeometry x="20" y="140" width="200" height="40" as="geometry"/>
        </mxCell>

        <!-- Report -->
        <mxCell id="report" value="10. Generate Report / HTML Output" style="shape=document;whiteSpace=wrap;html=1;fillColor=#ffe6cc;" vertex="1" parent="1">
          <mxGeometry x="1800" y="260" width="220" height="100" as="geometry"/>
        </mxCell>

        <!-- Connections -->
        <mxCell id="e1" edge="1" parent="1" source="folder" target="trigger">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e2" edge="1" parent="1" source="trigger" target="pipeline"/>
        <mxCell id="e3" edge="1" parent="1" source="pipeline" target="api"/>
        <mxCell id="e4" edge="1" parent="1" source="api" target="auth"/>

        <!-- Auth decision -->
        <mxCell id="e5" edge="1" parent="1" source="auth" target="process">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <mxCell id="e6" edge="1" parent="1" source="auth" target="unauth">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>

        <!-- Processing -->
        <mxCell id="e7" edge="1" parent="1" source="process" target="ai"/>
        <mxCell id="e8" edge="1" parent="1" source="ai" target="report"/>

      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
