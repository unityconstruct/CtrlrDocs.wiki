
### Lua Files/Methods
- add method headers with @param and @return annotations
  - this adds intellisense hover-info to help with learning & quickly getting around
  - @param will indicate what methods want
  - @param, if typed, should at least WARN if data types matching ( haven't tested compile/runtime fully to prove this )

![image](https://github.com/unityconstruct/CtrlrDocs/assets/40268430/80ee5e52-ed48-47e5-adbb-d32f6df20931)


### Lua Editor: Come up with best practices
Example: XStation - Seems a model of best practice, but Lua Lib not too approachable ( & likely no there was intention for it to be approachable... just functional )
- _Note: mostly note to self here_
- Think this panel was the reason I even found Ctrlr, then spazzed when I found that Ctrlr was an open source env for this type of stuff
- After parsing several panels, seemed this creator had a solid grasp of design principles/patterns & organization.
- Most methods were device agnostic, but vague on their purpose & have no intellisense-tastic action for understanding design/implementation.
- uses some advance principles, such as the LCD on-the-fly graphics generation
- Extracting methods out so I have a nice re-useable toolkit that is self-documenting and intuitive to draw from.
- The larger the library, the more self-documenting it is & more examples available for learning
- [ ] Lua Lib appears to live in the XML panel definition... 

![image](https://github.com/unityconstruct/CtrlrDocs/assets/40268430/8f6fc3e5-6db7-4909-957b-d2e408eaf5cf)

### Example of Doxygen Comments
Note: Doxygen encourages these in headers vs source files
![image](https://github.com/unityconstruct/CtrlrDocs/assets/40268430/41969ddd-2dd5-40a9-b29c-c00aa16e1c80)


