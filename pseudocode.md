```python
class PlannerState:

    source = None
    payload = None
    execution_result = None


def validate_request(state):

    if not state.source:
        raise Exception("Source is missing")

    return state


def planner_router(state):

    if state.source == "id_card":
        return "id_card_agent"

    elif state.source == "address_change":
        return "address_change_agent"

    elif state.source == "enquiry":
        return "enquiry_agent"

    else:
        raise Exception("Unsupported source")


def id_card_agent(state):

    state.execution_result = {
        "message": "ID Card Request Processed"
    }

    return state


def address_change_agent(state):

    state.execution_result = {
        "message": "Address Change Processed"
    }

    return state


def enquiry_agent(state):

    state.execution_result = {
        "message": "Enquiry Processed"
    }

    return state


def response_generator(state):

    return {
        "status": "success",
        "result": state.execution_result
    }


START

state = validate_request(state)

next_node = planner_router(state)

IF next_node == "id_card_agent":
    state = id_card_agent(state)

ELIF next_node == "address_change_agent":
    state = address_change_agent(state)

ELIF next_node == "enquiry_agent":
    state = enquiry_agent(state)

response = response_generator(state)

RETURN response

END
```
