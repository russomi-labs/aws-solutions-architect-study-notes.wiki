## Architectural Patterns

- Loosely Coupled Architecture
  - Components can stand independently and require little or no knowledge of the inner workings of the other components.
  - Layers of abstraction
  - Permits more flexibility
  - Interchangeable components
  - More atomic functional units
  - Can scale components independently

- Horizontal Scaling
  - Add more instances as demand increases
  - No downtime required to scale up or down
  - Automate using Auto-scaling Groups
  - Theoretically Unlimited

- Vertical Scaling
  - Add more CPI and/or RAM to existing instance as demand increases
  - Requires restart to scale up or down
  - Would require scripting to automate
  - Limited by instance size
