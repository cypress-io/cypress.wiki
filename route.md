```
      cy.route({
        method: "DELETE",
        url: /asset_statuses\/\d+/,
        status: 412,
        response: {
          assetsCount: 45
        }
      })
```