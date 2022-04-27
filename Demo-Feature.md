# To-do-list
For this feature, users are able to create and delete their proper to-do-list. We try to implement reusable components in order to make our code clean as much as possible we can. 

1. Create a route
We add a demo-feature route in Router.tsx file

`export const routes = {
  DEMO_FEATURE: '/demo-feature',
};

export const Router = () => (
  <Routes>
    <Route path={routes.DEMO_FEATURE} element={<DemoFeature />} />
  </Routes>
);`

2. Create a DemoFeature component

