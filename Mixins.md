### rem
```
const Test = styled.div`
  height: ${rem(420)};
`;
```

### opacify
```
const Test = styled.div`
  background: ${opacify('#FFFFFF', 0.5)};
  color: ${opacify('rgba(0, 0, 0, 0.5)', 0.2)};
`;
```

### transparentize
```
const Test = styled.div`
  background: ${transparentize('#FFFFFF', 0.5)};
  color: ${transparentize('rgba(0, 0, 0, 0.7)', 0.4)};
`;
```

### flex
```
const Test = styled.div`
  ${flex('row', 'center', 'flex-start')}
`;
```

### grid
```
const Test = styled.div`
  ${grid(4, 10, 20)}
`;
```