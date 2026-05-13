```text
START

RECEIVE request_json

---------------------------------------------------
STEP 1 : Validate Request
---------------------------------------------------

IF request_json is empty THEN
    RETURN error response "Invalid Request"

IF source key is missing THEN
    RETURN error response "Source is required"

EXTRACT:
    source = request_json["source"]
    payload = request_json["payload"]

LOG "Request validated successfully"

---------------------------------------------------
STEP 2 : Planner Router
---------------------------------------------------

IF source == "id_card" THEN

    LOG "Routing to ID Card Agent"

    CALL ID_CARD_AGENT(payload)

ELSE IF source == "address_change" THEN

    LOG "Routing to Address Change Agent"

    CALL ADDRESS_CHANGE_AGENT(payload)

ELSE IF source == "enquiry" THEN

    LOG "Routing to Enquiry Agent"

    CALL ENQUIRY_AGENT(payload)

ELSE

    LOG "Unsupported source received"

    RETURN error response "Unsupported source"

---------------------------------------------------
STEP 3 : Execute Agent
---------------------------------------------------

STORE agent response into execution_result

---------------------------------------------------
STEP 4 : Response Generator
---------------------------------------------------

CREATE final_response

final_response = {
    "status": "success",
    "source": source,
    "result": execution_result
}

RETURN final_response

END
```
