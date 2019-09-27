### is
```
const Test = styled.div`
  ${is('enabled')`color: green`};
`;
const Example = () => <Test enabled>test</Test>;
```

### isnt
```
const Test = styled.div`
  ${isnt('enabled')`color: green`};
`;
const Example = () => <Test>test</Test>;
```

### isAny
```
const Test = styled.div`
  ${isAny('size', ['small', 'medium'])`color: green`};
`;
const Example = () => <Test size="small">test</Test>;
```

### isntAny
```
const Test = styled.div`
  ${isntAny('size', ['small', 'medium'])`color: green`};
`;
const Example = () => <Test size="large">test</Test>;
```

### value
```
const Test = styled.div`
  width: ${value('size')};
`;
const Example = () => <Test size="4rem">test</Test>;
```

### swap
```
const Test = styled.div`
  color: ${swap('enabled', 'green', 'red')};
`;
const Example = () => <Test enabled>test</Test>;
```

### choose
```
const sizes = {
  small: '10px',
  medium: '20px',
  large: '30px',
};
const Test = styled.div`
  width: ${choose('size', sizes)};
`;
const Example = () => <Test size="medium">test</Test>;
```

### over
```
const Test = styled.div`
  ${over('amount', 10)`color: green`};
`;
const Example = () => <Test amount={11}>test</Test>;
```

### under
```
const Test = styled.div`
  ${under('amount', 10)`color: green`};
`;
const Example = () => <Test amount={9}>test</Test>;
```