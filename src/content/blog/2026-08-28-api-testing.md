---
title: "Automate the 90%: A Pragmatic API Testing Strategy"
description: >
  Automate contract, smoke, regression, performance, security and E2E tests with
  Postman and build an API testing strategy that scales.
pubDate: 2026-12-16
author: Max
draft: false
hero: /uploads/chatgpt-image-aug-28-2026-02_39_36-pm.png
tags:
  - API testing
  - test automation
  - Postman
  - contract testing
  - smoke testing
  - regression testing
  - performance testing
  - Playwright
  - CI/CD
---
# Automate the 90%: A Pragmatic API Testing Strategy for Scaling Platforms

*How contract, smoke, regression, performance, security and E2E tests fit together, and how to automate them with Postman.*

**TL;DR:** Automate the roughly 90% of your tests that can be automated, put the focus on the API layer, and keep the remaining 10% for humans. This post walks through six test types and shows how to automate each of them in Postman.

**In this post**
- [Contract Testing](#contract-testing)
- [Smoke Testing](#smoke-testing)
- [Regression Testing](#regression-testing)
- [Performance Testing](#performance-testing)
- [Security Testing](#security-testing)
- [E2E and Front-end Testing](#e2e-and-front-end-testing)
- [Conclusion](#conclusion)

---

In the beginning, there was milk and honey, so they say...


Imagine a company developing a completely new eCommerce platform from scratch. Money is plentiful, and the goal on the horizon is to supply the core business with a distribution channel for their products. The sky is the limit. 


The times are so plentiful that many previous decisions are called into question. UIs that are not modern or accessible enough are redesigned, working legacy APIs are torn down and rebuilt, established process definitions are reinvented, and the decision is made to rebuild the whole rocket ship aimed at the moon. People are needed to meet the rising need for innovation, and so they arrive. 


The project starts strong: everyone has the highest hopes and puts immense energy into their artifacts. User stories are written, developers playfully fight for the right to take on the most innovative user stories, and timelines are met. This is exactly what turns out to be the problem. It is not the developers' ambition but the sheer scale at which features leave the production chain without thoughtful automated testing. Manual testers try to keep up with the volume of testing artifacts, and soon the team starts to throw test automation engineering capacity at the project without a strategic battle plan. The endeavor proves predictably short-lived.


The reality check comes soon, and this is the lesson that everyone has probably heard before but was naive enough to think would not hit them:


**Software testing is no commodity. A software testing strategy and test automation are the foundation of any scaling modern software platform. Software testing and rigorous planning must not and cannot be omitted. Period.** 


Automated software testing does not produce tangible business results. In fact, the absence of a testing strategy and automation project leads to tangible negative results. Every project manager, CTO or product manager should therefore find the need to invest in a testing framework obvious. If the business objectives can't be met because the software quality is not on par with the business demand, no revenue can be generated, and technical debt increases, which is directly related to financial debt and thus to a reduction in revenue. 


Ad hoc testing may work for a single Scrum team with a limited project scope, but in an agile context, where the majority of people produce interconnected software components, things that worked manually before just don't scale up. 


I want to show you my understanding of software testing for scaling platforms and some shortcuts that I think are reasonable to take. They focus on the aspect of API testing for logical business verification. 


Software tests can generally be viewed from two distinct angles:


1. Software testing by testing level (what and how are we testing)
2. Software testing by quality attribute (what metric are we testing on)


Let's first look at the tests from the testing-level perspective:


| Testing Type | Description | Automation Potential |
|--------------|-------------|----------------------|
| Unit Testing | Tests a single function or class in isolation | Fully automated per se. Can run as part of CI/CD |
| Integration Testing | Tests the integration of two or more components | Full automation potential. Can run as part of CI/CD |
| Contract Testing | Whether a service adheres to the specified request / response schema | Full automation potential. Can run as part of CI/CD |
| E2E Testing | Tests the full application end to end, often from the UI to the backend, also often including all dependencies | Mixed but possible. UI tests can be automated through frameworks like Playwright, but they can sometimes be flaky and slow. Once successfully automated, this is the holy grail of testing and scales well |
| Smoke Testing | Tests a handful of critical testing paths to ensure "the core business flows did not break". | Full automation potential. Can run as part of CI/CD |
| Sanity Testing | A narrow, quick check on a specific area to ensure functionality | Full automation potential. Can run as part of CI/CD, but it is often a quick manual test, as automation often isn't worth the time investment |
| Regression Testing | Checks the business functionality of an application after a change | Ideally fully automated, with high potential but higher maintenance effort. Can and should run as part of CI/CD. Should also cover non-critical business paths. |
| User Acceptance Testing | Tests the expected user behavior of a system. | By definition a manual test that real users sign off on, which is the point of this test |


That's quite a few different spots to test, but luckily that is not a workload for one testing role. The individual test types scale well across the team's individual roles. While unit tests are typically implemented by engineers during implementation or even by AI, E2E tests are typically designed and implemented by test engineers with the help of experienced business staff with knowledge of the complete architecture. Regression tests are typically designed by business analysts and implemented by either themselves, test engineers, AI or developers, and user acceptance tests are usually done by the business departments at which the delivery is aimed. This is their way of ensuring they get what they paid for. 


So now we know what and how we can test. But it is also important to measure specific metrics. Metric- or KPI-based tests usually don't test the complete business logic. They tend to measure isolated values, which you can keep track of. These are often, but not exclusively, non-functional aspects. These are:


| Testing Type | Description | Automation Potential |
|--------------|-------------|----------------------|
| Performance Testing | Checks the performance of a system under load and extreme traffic | Mixed to high. Performance tests can be automated, but adjusting thresholds and maintaining the tests depending on the expected traffic is usually a manual task. Can run as part of CI/CD |
| Security Testing | Checks systems for security vulnerabilities | 50/50. Static and dynamic code analysis can be fully automated and be part of CI/CD. Penetration testing, on the other hand, is a manual task and usually done by specialists. That said, AI solutions for this are also on the rise. |
| Usability Testing | Checks if a system can be used by human beings without friction. A new variant of this is also coming: usability testing for AI agents. Probably part of a later post. | Mostly manual and done by real humans. AI can help on this aspect but not yet fully cover all parts of it. |
| Accessibility Testing | Checks if the system works for people using assistive technology. In the EU, this is legally required for many consumer-facing products and services under the European Accessibility Act (in effect since June 2025). | Mixed. Automated linters catch a big portion of issues, but screen reader walkthroughs still need a person. |
| Compatibility Testing | Checks if a system behaves coherently across different usage environments (like browsers or operating systems) | Mixed. Grids like BrowserStack or Selenium Grid automate execution, but visual review often still needs a human eye |
| Exploratory Testing | Unscripted, often scenario-based testing to catch what automated tests didn't find. | Manual by definition. If it were scripted, it could be automated |


You might be asking yourself now: "With all these types of tests, how can I ensure the quality of my system without spending a fortune on different test types?"

The problem with many of the mentioned tests is their speed and automation potential. UI tests with headless browsers can take a long time and manual tests don't scale very well. While accessibility tests should never be omitted, I think the Pareto principle describes the sweet spot we are aiming for: Let's automate the 80% or even 90% that can be automated, as this investment pays back the fastest, and focus on the remaining 10% manual tests with a few dedicated resources. 


The real sweet spot I am aiming for is API testing. API testing covers a large part of the aforementioned areas and, at its core, the complete business functionality: the connection between front end and back end.

In full disclosure: I work for Postman as a Solution Engineer, so it seems obvious to me to automate the aforementioned testing types through Postman. I tried to be honest in the table below about where that works fully and where Postman only helps.

Let me show you what automated API tests can cover today:


| Testing Type / Dimension | Covered via Postman? | How It Works & Pragmatic Sweet Spot |
|--------------------------|----------------------|-------------------------------------|
| **Contract & API Integration** | Yes | Validates request/response schemas, payload structures, and inter-service communication directly in your CI/CD pipeline. |
| **Smoke & Business Regression** | Yes | Automates core business logic (e.g., cart handling, checkout, payment flows) headlessly. Fast execution and significantly lower maintenance than full UI test suites. |
| **Performance Testing** | Yes | Runs load and stress tests against critical API endpoints, locally or from the Postman cloud, to spot traffic bottlenecks before going to production. |
| **Security Testing** | Partial | Governance rules check your API specs at design time, while the Wiz integration and secret scanning surface vulnerabilities and leaked credentials. This complements penetration testing but does not replace it. |
| **E2E & UI Testing** | Partial | Your Playwright UI tests stay in your Git repo. Postman runs them, captures the API traffic they cause and reports the results alongside your API tests. |
| **Accessibility & Usability** | No (10% manual focus) | Accessibility linters can run inside your Playwright scripts, but real human screen-reader walkthroughs and UX checks belong to the 10% manual effort. |

In the following, I will guide you through the individual testing types and how they can be automated using the Postman Stack. Unit, sanity, user acceptance, usability, accessibility, compatibility and exploratory testing are out of scope for this post.

## Contract Testing

This is where Postman really shines. If you're familiar with Postman, you know that its core DNA is API testing. Postman started out as an API testing Chrome extension and quickly became a platform around APIs. 

![The Scripts tab of a Postman request with the Pre-request and Post-response sections](/uploads/01-postman-request-scripts.png)

Once you create a Collection and a request in Postman, two tabs appear in the UI of that request: [Pre-request and Post-response](https://learning.postman.com/docs/tests-and-scripts/write-scripts/intro-to-scripts). They are just what the names imply. Those fields are meant for JavaScript scripts that either run before a request is sent or after a response is received. 
If you need to handle dynamic request modification, dynamic header changes or test data preparation, all of that would belong in the pre-request script. In this script, you could also call a [dataset](https://learning.postman.com/docs/tests-and-scripts/datasets/overview) to iterate over, which could be either a local CSV file or a remote database (e.g. MySQL, Postgres etc.). 
Once the request has run, the post-response script is what handles the assertion of your defined test cases. In this section of the UI, you would place your [contract tests](https://learning.postman.com/docs/tests-and-scripts/write-scripts/test-examples) and regression tests (more on them later). These assertions would make sure your response still adheres to what you expect. To facilitate the creation of these test cases, a predefined set of snippets is available, but I would personally use the included [agent mode](https://learning.postman.com/docs/use/agent-mode/overview) to create the required tests for me. 

![The snippets panel next to the Post-response script editor](/uploads/02-postman-test-snippets.png)

### What a contract test looks like

A contract test checks that a response still matches what the consumers of your API rely on: the status code, the required fields and their types. Here is a minimal example for an order endpoint, using the [JSON Schema assertion](https://learning.postman.com/docs/tests-and-scripts/write-scripts/postman-sandbox-reference/pm-response) that is built into Postman:

```javascript
const schema = {
  type: 'object',
  required: ['id', 'status', 'total'],
  properties: {
    id: { type: 'string' },
    status: { type: 'string', enum: ['CREATED', 'CONFIRMED', 'SHIPPED'] },
    total: { type: 'number' }
  }
};

pm.test('Status code is 200', function () {
  pm.response.to.have.status(200);
});

pm.test('Response matches the order contract', function () {
  pm.response.to.have.jsonSchema(schema);
});
```

If a developer renames `total` to `totalAmount` or turns it into a string, the second test fails right in the pipeline, long before a consumer notices.

Next time you run a request, you will see a visual representation of the success of the new test cases and, depending on the outcome, you can specify what should happen in the next request's pre-request script. For example, you could steer to another specific request only in case a 400 error is returned.

If you rely on a few scripts in many requests, it is recommended to use the included [package manager](https://learning.postman.com/docs/tests-and-scripts/write-scripts/packages/package-library), so you and your colleagues can all reuse your work.

![The Postman package library](/uploads/03-postman-package-library.png)

Now, a single manual run is nice, but how can we automate this further?
Running functional tests and performance tests (more on them later) can be automated in Postman, depending on your requirements. You can call the execution of a collection with tests included either via the [CLI](https://learning.postman.com/docs/postman-cli/postman-cli-overview), via the API or directly from within your [CI/CD](https://learning.postman.com/docs/tests-and-scripts/run-tests/run-tests-with-ci-cd) as part of your workflow. Postman offers working snippets for all of them. This way, a defect should rarely hit your production system because it is caught right when a developer or an AI commits a new code change. This is also a good way to make sure a breaking change never arrives at your customers' end. 

## Smoke Testing

As per the definition, a smoke test is *"a fast, lightweight check run right after a build or deployment to confirm the service is up and its core paths aren't completely broken"*. That's what it essentially is. Smoke tests usually don't cover the complete business logic with every single edge case possible. Smoke tests are meant to ensure basic functionality of a service or an integrated service solution by running the most important business flows in a short time. For smaller code changes, smoke tests usually suffice and give quick feedback to the agent or human developer if they want to make sure their changes don't break the overall functionality. Of course, this does not replace a full regression suite, which should always be executed after larger code changes that involve multiple locations in a codebase. 

To create smoke tests, it is usually recommended to have a look at your real production logs and identify the most common 80% of your requests, without the edge cases. What does a successful checkout look like? What requests are executed when your inventory is retrieved? What does the most common illegal request look like? Focus on these requests and write them down. A good spot to take note of your domain-specific API knowledge can be the collection or workspace documentation in Postman, right where the API requests and tests are created, or simply in Confluence. A list of test cases could look like this:


| Test Case | Scenario | Customer | Product | Price | Expected Result |
|-----------|----------|----------|---------|-------|-----------------|
| TC-01 | Verify login: registered customer logs in with valid credentials | Anna Schmidt | n/a | n/a | Customer lands on dashboard |
| TC-02 | Verify product search: customer searches for a product by name and opens the detail page | Jonas Weber | Wireless Headphones | 89.99 EUR | Product page shows correct name and price |
| TC-03 | Verify add to cart: customer adds a product to the cart and checks the total | Maria Fischer | Running Shoes | 119.00 EUR | Cart shows 1 item and total of 119.00 EUR |
| TC-04 | Verify checkout: customer completes an order with a valid payment method | Lukas Becker | Coffee Machine | 249.50 EUR | Order confirmation is displayed and email is sent |
| TC-05 | Verify order history: customer opens order history after a completed purchase | Sophie Wagner | Backpack | 59.90 EUR | New order appears with status "Confirmed" |
| ... | ... | ... | ... | ... | ... |

Once that's done, it is time to implement these tests. The best practice I found is to create a separate QA [workspace](https://learning.postman.com/docs/collaborating-in-postman/using-workspaces/overview) in Postman and create a new [collection](https://learning.postman.com/docs/design-apis/collections/overview) called "Smoke Test". In this collection, you would define your API requests and post-response scripts the same way you would define them for your contract tests, but in a logical order to follow your business flows. This generally involves calling more than one endpoint in sequence.
To chain requests in Postman, there are multiple ways. The one we are using in this example is to [set the next request by name](https://learning.postman.com/docs/tests-and-scripts/running-collections/building-workflows) in the Post-response tab as follows:

```
pm.execution.setNextRequest('The name of my second request');

// we can also add conditions:

if (pm.response.code === 200) {
    pm.test('Response of the first request was successful', function () {
        pm.expect(json.isSuccessful).to.be.true;
        // continue with next request
    });
} else {
    pm.test('Operation still in progress with 202 Accepted', function () {
        pm.response.to.have.status(202);
    });
    // Operation still in progress — poll again
    pm.execution.setNextRequest('Name of the polling request');
}
```

This way, we can chain together multiple requests and create branching and nested scenarios. We can also ask the [agent mode](https://learning.postman.com/docs/use/agent-mode/overview) in Postman to create a markdown flow of the complete smoke test collection so we have a visual representation.

### Integrating the tests into your CI/CD

After creating your complete smoke test collection, it is recommended to include the execution of this collection with every commit before a deployment of your codebase. This is why we are creating the tests in the first place. This gives us certainty that at least the majority of business-critical paths still work after a code change. So let's do this.

First we click on the three little dots next to our smoke test collection.

![The context menu of a collection with the Run option](/uploads/04-collection-context-menu-run.png)

Here, we choose [*Run*](https://learning.postman.com/docs/tests-and-scripts/running-collections/intro-to-collection-runs/configure-collection-run). In this window, we can already run our collection locally to make sure all tests perform as expected when running the complete sequence of requests. 

To integrate them into our CI/CD, we can click on [*Configure CI/CD*](https://learning.postman.com/docs/tests-and-scripts/run-tests/run-tests-with-ci-cd), choose our pipeline provider and copy the workflow snippet into one of the supported providers. The last step is to generate a Postman [API key](https://learning.postman.com/docs/administration/managing-your-team/managing-api-keys) under settings (Cog icon in the top right -> Account Settings -> API Keys) and save that as a repository secret. 

Now your complete scenarios run on every commit. Use them as a hard quality gate and stop the propagation to production when your tests fail. 

## Regression Testing

When I said smoke tests cover the majority of business-critical flows, you might've asked yourself how we deal with the rarest edge cases? They are not forgotten. Smoke tests and regression tests can be technically the same sort of test, but they answer different questions. 

Smoke testing asks: "Is this build even worth testing?"
A smoke test is a small, fast set of checks on the most critical paths. Can the app start? Does login work? Does the main endpoint return a 200? If any of these fail, the propagation to prod is stopped. The name comes from hardware: power it on, and if smoke comes out, there is no point checking anything else.

Regression testing asks: "Did my change break something that used to work?"
A regression suite is broad and deep. It re-runs existing tests across features, edge cases and integrations to confirm that new code has not damaged old behavior. It is slower, and it is where you find the subtle breakage, such as a renamed field that quietly breaks a downstream consumer.

Smoke tests and regression tests are sequential, not competing. A common mistake is to let your smoke tests grow to a size where they no longer execute fast. If they become too exhaustive and long-running, they become bad smoke tests. The purpose of a smoke test is to give agents and human developers fast feedback, while a regression test can easily take an hour, depending on your backend and the hardware it is running on. 

Other than that, the setup in Postman is mostly the same. You'd define your domain-specific test scenarios in Postman or Confluence, integrate them into your script tabs and run them from within your CI/CD or ad hoc.

A typical regression test is data-driven: one request, many scenarios. Put the scenarios, edge cases included, into a CSV file and select it when you run the collection:

```
product,quantity,coupon,expectedStatus,expectedTotal
Running Shoes,1,,200,119.00
Running Shoes,2,SAVE10,200,214.20
Backpack,1,EXPIRED10,200,59.90
Coffee Machine,0,,400,
```

The request body references the columns as variables, for example `{"product": "{{product}}", "quantity": {{quantity}}, "coupon": "{{coupon}}"}`. The post-response script then compares the response with the expected values of the current row:

```javascript
const expectedStatus = Number(pm.iterationData.get('expectedStatus'));

pm.test(`Status is ${expectedStatus}`, function () {
  pm.response.to.have.status(expectedStatus);
});

if (expectedStatus === 200) {
  const expectedTotal = Number(pm.iterationData.get('expectedTotal'));
  pm.test(`Total is ${expectedTotal}`, function () {
    pm.expect(pm.response.json().total).to.eql(expectedTotal);
  });
}
```

Each CSV row becomes one iteration and one line in the results, so covering a new edge case means adding a row, not writing new code.

A CSV file is a good start, but Postman also supports the integration of [external data sources](https://learning.postman.com/docs/tests-and-scripts/datasets/overview). This way, you can also connect your remote test database to Postman. It is common to have databases, for example with test users or test purchases, that you want to perform your tests with. They can now be integrated into Postman and referenced via:
```
const ds = pm.datasets('customer-dataset-id');
```

## Performance Testing

Performance tests ([docs](https://learning.postman.com/docs/tests-and-scripts/performance-testing/testing-api-performance)) measure the raw performance capability of your backend. They do not generally answer how well your service fulfills all business requirements. They answer the question "How many people can use my services at the same time?". Imagine it's Black Friday week and you are publishing a discount campaign at noon. Your visitor count might increase by a couple of hundred percent in a short time. Your backend has to handle a much higher number of purchases in a short time. A performance test simulates this user behavior on a test system, which should be equipped just like your production environment, at least for the duration of the test. This way, you get comparable results. 

First, it is important to analyze and understand two key aspects:
- How many users are expected to visit my service at maximum?
- What functional flows will they perform on my service?

Once that's identified, we can create a test profile for our performance test. A test profile might look like this:

| Phase | Test Type | Duration | Virtual Users | Ramp Pattern | Business Scenario (Orders per Minute) | Success Criteria |
|-------|-----------|----------|---------------|--------------|---------------------------------------|------------------|
| 1 | Baseline | 30 min | 500 | Constant | Normal weekday traffic before the campaign (40) | Avg response time under 1.5 s, error rate under 0.1% |
| 2 | Load | 60 min | 2,000 | Ramp up over 15 min | Campaign teaser is live, early visitors browse and fill carts (150) | 95th percentile under 2 s, error rate under 0.5% |
| 3 | Stress (Peak) | 45 min | 10,000 | Spike within 5 min | Black Friday discount starts at noon, visits and purchases surge (900) | 95th percentile under 3 s, error rate under 1%, no payment failures |
| 4 | Soak | 4 h | 5,000 | Constant | Sustained high traffic throughout the campaign day (450) | No memory leaks, stable response times, no degradation over time |
| 5 | Spike Recovery | 30 min | 12,000 to 1,000 | Sudden drop | Flash deal ends and traffic falls sharply (900 to 60) | System returns to baseline response times within 5 min |
| ... | ... | ... | ... | ... | ... | ... |

If we render this profile as graph, the expected load looks like this:

![Expected virtual-user load over time for the five test phases](/uploads/05-performance-load-profile-graph.png) 

To create performance tests in Postman, we start by creating a new collection, just as before, with the business flows and API requests we want to test. Next, we again click on the three little dots next to the collection and select "Run". Instead of "Functional", we now select "Performance Test". 
Postman offers four different [test profiles](https://learning.postman.com/docs/tests-and-scripts/performance-testing/performance-test-configuration) that you can align with your expected load profile:
- Fixed: The maximum number of virtual users is used from start to finish
- Ramp Up: The number of virtual users increases from an initial load to the maximum
- Spike: The load climbs from a base load to the maximum and then falls straight back to the base load
- Peak: Just like Spike, but the maximum is held steady for a while before the load falls back to the base load

Mapped to our profile above, the baseline and soak phases are *Fixed*, the load phase is a *Ramp Up*, the stress phase is a *Peak* and the spike recovery is a *Spike*.

Next, we set the number of virtual users and the test duration. To actually run this test, we first select where to run it (in the app, in the [Postman CLI](https://learning.postman.com/docs/postman-cli/postman-cli-run-performance-test) or in the Postman Cloud). Integration into your CI/CD can be done just as before, if you want this test to be part of your pipeline:
 
```
postman performance run [COLLECTION_ID] \
            --environment [ENVIRONMENT_ID] \
            --runner postman-cloud \
            --load-profile peak \
            --peak-vu 10000 \
            --duration 45 \
            --pass-if "less_than(p95, 3000)" \
            --output ndjson | tee perf-results/raw.ndjson
```

This command mirrors Phase 3 of our profile: a peak load profile with 10,000 virtual users for 45 minutes (the duration is given in minutes). The run fails if the 95th percentile exceeds 3,000 ms, which makes it usable as a quality gate in your pipeline. `--runner postman-cloud` generates the load from Postman's cloud instead of your own machine. Without it, the test runs locally. Check the limits of your plan for virtual users and cloud runs.

One thing to be cautious about, as I ran into the same pitfall myself: When executing the test from within your app, the test performance is limited by the machine you are running the test on, as well as by your internet connection. Let's say you are selling concert tickets and expect 20,000 people to open the website at midnight to buy the tickets. That is something your ordinary home internet connection with a MacBook probably could not simulate. Therefore, Postman provides cloud-based tests (available on paid plans).

## Security Testing

Security testing covers the non-functional aspect of your application that relates to how securely it is built. 

In Postman, there are a few ways to assert the security of your application:
- [Governance rules](https://learning.postman.com/docs/api-governance/api-governance-overview)
- [Repository scanning (Wiz Integration)](https://learning.postman.com/docs/api-catalog/security)
- [Credential detection and securing](https://learning.postman.com/docs/administration/managing-your-team/secret-scanner/overview)


### Governance rules

In Postman, you can specify rules that your API specifications must adhere to. This way, your developers and agents don't have to memorize all OWASP Top 10 vulnerabilities; they are simply enforced by default at coding time. When a rule is violated, an error is thrown right inside Postman.

These rules are specified in [Spectral](https://learning.postman.com/docs/api-governance/configurable-rules/spectral). An example of these rules can be seen here:

```
rules:
  owasp-global-oauth-scopes-defined-oas3:
    description: Scope for OAuth scheme used in security field is not defined in the securityScheme declaration.
    message: "OAS3: Scope for OAuth scheme used in security field is not defined in the securityScheme declaration."
    severity: info
    formats:
      - oas3
    given: "$"
    then:
      field: security
      function: validateOauth2Scopes
      functionOptions:
        specificationType: openapi3
```

This single rule checks that every OAuth scope used in an operation's `security` field is also declared in the spec's security scheme. With `severity: info` it only shows a hint. Set it to `error`, and a violating spec gets flagged as an error right inside Postman. A full ruleset is simply many of these blocks next to each other.

These rules can be extended with [custom code](https://learning.postman.com/docs/api-governance/configurable-rules/configuring-custom-governance-functions) and assigned to single workspaces only or to all workspaces within your organization. Further rules a company could define include *PSD2 (Banking)*, *FAPI (Banking)* or *NDC (Airline & Tourism)*, among others.

### Repository scanning (Wiz Integration)

Postman has a Wiz integration. The Wiz integration into Postman's [API Catalog](https://learning.postman.com/docs/api-catalog/overview) overlays known exploitable vulnerabilities, secrets and misconfigurations onto the services that developers manage in the platform, including orphan services in non-production environments that traditional tooling typically misses. Rather than routing alerts through an external dashboard, the integration surfaces one-click remediation commands that developers can run directly in their environment, keeping the fix inside the same interface they use every day.

To access the Wiz integration in Postman, open the API Catalog and select ["Security"](https://learning.postman.com/docs/api-catalog/security). This gives you an additional overview of the security posture of your application.

![The Security view of the API Catalog with Wiz findings](/uploads/06-api-catalog-wiz-security.png)

### Credential detection and securing

Postman offers a cloud [secrets dashboard](https://learning.postman.com/docs/administration/managing-your-team/secret-scanner/secrets-management-dashboard) that shows a list of all secrets your employees handled in a non-compliant way, i.e., putting secrets in plain variables rather than storing them encrypted in a vault. Your company can either bulk-move these credentials into one of the [Postman Vaults](https://learning.postman.com/docs/use/postman-vault/postman-vault-secrets) or set a policy for what happens the next time a credential that should be secured is stored in an insecure location. This way, the developer or AI agent does not even have the choice to override the company policy and still persist unencrypted secrets. As a result, the risk of storing secrets inside a repository is greatly reduced, and the developer does not even have to memorize a single rule.

![The secrets management dashboard](/uploads/07-secrets-management-dashboard.png)

### Postman's own certifications

Since you hand your API definitions and test data to a platform, it is fair to ask how that platform is secured. Among others, Postman lists SOC 2 Type II, ISO 27001, ISO 42001, PCI DSS, HIPAA, GDPR, CCPA/CPRA, CSA STAR and TX-RAMP on its [security page](https://www.postman.com/security/), where you can also find the related compliance documents.

## E2E and Front-end Testing

Playwright is one of the most beloved and most hated front-end testing frameworks at the same time. It is widely used and enables you to simulate website interactions, like clicking a button, via programmatic code. This enables the quality engineer to programmatically define scenarios that humans or agents would perform on a website, and play them back at scale to make sure the website or application still behaves as expected, even after a code change is deployed. 

Postman is famous for API testing, but did you know that Postman also supports [Playwright tests](https://learning.postman.com/docs/tests-and-scripts/test-applications/overview) while collecting the test results?

As described in [this article](https://blog.postman.com/postman-playwright-integration-testing-ui-and-api-together/) published in May 2026, it is possible to use the Postman-Playwright integration to execute Playwright tests as part of your workflow.

The following sequence shows how to install and run Playwright tests from your terminal and send the results to Postman:

```
$ npm install -g postman-cli
$ npm install -D postman-playwright
$ npm init playwright@latest
#Creating folder and file structure
#...User edits tests/example.spec.ts...
$ npx playwright test
$ npx playwright show-report

$ postman login
$ postman app init
? Which collections should we validate against?
❯ ✓ User Management API
? Select the default environment? 
  Local Development
❯ User Permissions API - Local 1  
  Production
? What command runs your UI tests?
❯ npx playwright test
  Custom command...
✓ Application Inventory initialized successfully!
✓ Created postman.config.cjs
✓ Added postman-playwright plugin to package.json
✓ Environment variables configured

$ CI=true postman application test
```

Once executed, the results of these tests can be viewed in Postman, with each individual step available to analyze and drill into, to see what succeeded and what failed. This is efficient if you use Postman's [agent mode](https://learning.postman.com/docs/use/agent-mode/overview) or the [MCP server](https://learning.postman.com/docs/reference/postman-api/postman-mcp-server/overview) to create the test files for you. Also, if you include the front-end code in the same repo, the Postman Agent has full access to your HTML files to identify where to click. So a change in the UI does not automatically break your tests. 

![The Application Inventory dashboard showing Playwright test results](/uploads/08-application-inventory-dashboard.png)

Another neat feature is that you can capture each individual API request that happens on the website while you perform your simulated clicks. These requests can include calls to the APIs you defined, but also, for example, calls to CDNs. 

You can do so with the following command: 

```
postman app test --capture-only
```

If you already use the [Git integration](https://learning.postman.com/docs/use/native-git/overview) of Postman, this command creates the folder pm-results/captures in the root of your repository. If you copy this folder over to your postman/collections folder, you automatically get a new collection with everything that's happening on your website. 



## Conclusion

I am sure you have some tests in mind that we did not cover, and I agree with you! But that was not the purpose of this article. If you read this far, you should now be able to automate your contract tests, regression tests, performance tests, front-end tests and vulnerability scans, with the great benefit of being able to consolidate all results in Postman. This gives you one holistic overview of your API and spec quality as well as the performance of your application as a whole.

Remember the eCommerce company from the beginning? Had they built these tests into their pipeline from day one, and if every team did the same, a large part of their testing strategy would already be done before the first manual tester fell behind.

In an upcoming post, I will look at usability testing for AI agents.

I hope you found this article useful. I appreciate your feedback.




