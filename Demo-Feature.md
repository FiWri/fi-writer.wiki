# To-do-list 
For this feature, users are able to create and delete their proper to-do-list. We try to implement reusable components in order to make our code clean as much as possible we can. 

1. Create a route
We add a demo-feature route in Router.tsx file

```
export const routes = { DEMO_FEATURE: '/demo-feature', };
export const Router = () => ( <Route path={routes.DEMO_FEATURE} element={} /> );
```

2. Create a DemoFeature component
It contains a title, a TodoList, and a CreateTodo component wrapped by a DemoFeatureLayout component. You will see how we make it clean and maintainable. Let's go!

```
const DemoFeatureLayout = (props: BoxProps) => (
  <Flex
    {...props}
    sx={{
      alignItems: 'center',
      flexDirection: 'column',
      justifyContent: 'center',
      height: '100%',
      width: '100%',
    }}
  ></Flex>
);
export const DemoFeature = () => {
  return (
    <DemoFeatureLayout>
      <Heading as="h1">
        <Trans id="demo-feature.title">ToDo List</Trans>
      </Heading>
      <TodoList />
      <CreateTodo />
    </DemoFeatureLayout>
  );
};
```

3. Create a CreateTodo component
This component contains an input and a button. Our goal is to create a list of items. You know how we do it.
* We use ```useState()``` hook in the ```CreateTodo``` function by declaring a current state ```todo``` and a function ```setTodo```. So basically, we pass it to the ```onChange``` event handler which takes the value of input "e.target.value".
* We create a custom hook ```useTodo()``` by declaring a function ```addTodo``` and passing it to the ```onClick``` event handler which takes the ```todo``` value. 

```
import { Trans } from '@lingui/macro';
import { useState } from 'react';
import { BoxProps, Button, Flex, Input } from 'theme-ui';

import { useTodo } from '~/features/demo-feature/hooks/useTodo';

const Layout = (props: BoxProps) => (
  <Flex
    {...props}
    variant="customBorderStyles.default"
    sx={{
      padding: '1em',
      margin: '1em',
    }}
  ></Flex>
);

export const CreateTodo = () => {
  const { addTodo } = useTodo();
  const [todo, setTodo] = useState('My todo');

  return (
    <Layout>
      <Input
        id="create-todo"
        onChange={(e) => setTodo(e.target.value)}
        value={todo}
      />
      <Button onClick={() => addTodo(todo)}>
        <Trans id="demo-feature.create-button">Add task</Trans>
      </Button>
    </Layout>
  );
};
```

3. Create a TodoList component

```
import { BoxProps, Flex } from 'theme-ui';

import { useTodo } from '../hooks/useTodo';
import { TodoItem } from './TodoList/TodoItem';

const Layout = (props: BoxProps) => (
  <Flex
    {...props}
    variant="customBorderStyles.default"
    sx={{
      flexDirection: 'column',
      padding: '1em',
      margin: '1em',
      minWidth: '25em',
    }}
  ></Flex>
);
export const TodoList = () => {
  const { todoList, deleteTodo } = useTodo();

  const todoItems = () =>
    todoList.map((todo) => (
      <TodoItem key={todo.id} todo={todo} deleteTodo={deleteTodo} />
    ));

  return <Layout>{todoItems()}</Layout>;
};
```


