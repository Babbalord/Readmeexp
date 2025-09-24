---
title: Operations
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
Aevo Websocket API Operations can be categorized into 2, `PUBLISH` and `SUBSCRIBE`.

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        Symbol
      </th>

      <th style={{ textAlign: "left" }}>
        Name
      </th>

      <th style={{ textAlign: "left" }}>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth ws-pub-tag">PUB</span></div>
      </td>

      <td style={{ textAlign: "left" }}>
        **PUBLISH**
      </td>

      <td style={{ textAlign: "left" }}>
        One time call to a specific `op` code. This similar to calling a HTTP request such as a `GET` or a `POST` request.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        <div class="ws-method-div"><span class="APIMethod APIMethod_fixedWidth ws-sub-tag">SUB</span></div>
      </td>

      <td style={{ textAlign: "left" }}>
        **SUBSCRIBE**
      </td>

      <td style={{ textAlign: "left" }}>
        Subscription to a channel. After subscribing successfully, the client will receive updates periodically from the server.
      </td>
    </tr>
  </tbody>
</Table>