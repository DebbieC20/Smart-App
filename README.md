# My Family Health Hub

Created by Deborah Cuadrado
Guttman Community College, CUNY
HL7 Break the Code – Fall 2026

## Application Link

https://debbiec20.github.io/Smart-App/

## Launch Instructions

1. Open the application link above.
2. Click Sign In.
3. Select a fictional patient in the SMART Health IT R4 sandbox.
4. Enter a fictional demonstration password and click Login.
5. Approve the requested permissions if prompted.
6. The application displays patient information, health conditions and laboratory results.

## Requirement 1: Working App and Clear Purpose

My Family Health Hub was created to help parents and caregivers organize health information and prepare for medical appointments.

As a mother of children with chronic health conditions, I understand how helpful it can be to have important medical information in one place.

I expanded the starter application by adding a health conditions section, recent laboratory results and a user-friendly dashboard.

## Requirement 2: FHIR Data Retrieval and Use

The application retrieves three FHIR R4 resources from the SMART Health IT sandbox:

- Patient: Displays the patient's name and date of birth.
- Condition: Displays health conditions and clinical status.
- Observation: Displays laboratory test names, values, units and dates.

The application uses client.patient.read() to retrieve the selected patient's information.

The Condition and Observation searches use the selected patient's ID to retrieve information associated with that patient.

## Requirement 3: SMART Workflow and Settings

Launch type: Patient standalone launch.

FHIR server: SMART Health IT R4 sandbox at launch.smarthealthit.org. The launch.html file constructs the sandbox FHIR server URL (iss).

Client ID: my_web_app. This identifies the demonstration application and is not a password, secret or access token.

Scopes:
- launch/patient: Requests patient context.
- openid and fhirUser: Request identity information.
- patient/Patient.read: Requests read access to patient information.
- patient/Condition.read: Requests read access to health conditions.
- patient/Observation.read: Requests read access to observations.

The application requests read-only permissions. Actual granted permissions depend on the authorization server.

Redirect URI:
https://debbiec20.github.io/Smart-App/index.html

The launch.html file uses FHIR.oauth2.authorize() to start SMART authorization and discover the sandbox authorization settings.

The noRedirect option returns the authorization URL, and the application directs the browser to that URL.

After patient login and authorization, the sandbox redirects the browser back to index.html with an authorization code.

FHIR.oauth2.ready() handles the return from authorization, exchanges the code for an access token and provides an authorized client for retrieving FHIR data.

The application uses the SMART FHIR JavaScript client library, version 3.0.0, stored in the repository.

## Requirement 4: Accurate and Understandable Information

Information is organized into three sections for easy viewing.

Missing information is displayed as Not recorded or Result not available. Unsuccessful requests are identified as unavailable.

The application displays up to ten recent laboratory observations returned by the sandbox, with dates shown so users can understand when results were recorded.

Missing records do not mean that a patient has no health conditions.

## Requirement 5: Responsible Development

All patient information used in this educational project is synthetic.

No real patient records, passwords, client secrets or access tokens are intentionally stored in the public source code or README.

The application is a read-only educational prototype, not a production healthcare application.

It displays one patient at a time and does not provide medical advice, diagnosis, treatment recommendations or access to real healthcare organizations. The library should be updated and security reviewed before any real-world use.

## Requirement 6: Not applicable

The optional Kill the Clipboard feature is not included in this version.
