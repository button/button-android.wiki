As part of the move from a single to multiple cards, we’ve made a few small breaking changes to the Checkout Interface API.

|          |                                       |
| -------- | ------------------------------------------- | 
| **From** | `checkout.setActiveCard(card)`              | 
| **To**   | `checkout.getCardList().insert(card, 0)`   | 

|          |                                    | 
| -------- | ------------------------------------------- | 
| **From** | `checkout.setActiveCard(null)`               | 
| **To**   | `checkout.getCardList().removeCard(key)` | 

*Note:  A* `*key*` *is a unique identifier for a card that can be any comparable object (e.g. a string)*

|          |                                     | 
| -------- | ------------------------------------------- | 
| **From** | `checkout.showActiveCard()`                 | 
| **To**   | `checkout.getCardList().showTopCard()`         | 

|          |                                      | 
| -------- | ------------------------------------------- | 
| **From** | `checkout.hideActiveCard()`                 | 
| **To**   | `checkout.getCardList().hideTopCard()`         | 





