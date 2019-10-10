### rem
+ number [required]
+ base [optional, default 16]
```javascript
const Test = styled.div`
  height: ${rem(420)};
`;
```

### opacify
+ color [hex, rgb, or rgba format]
+ adjustment [how much more opaque, from 0-none to 1-fully opaque]
```javascript
const Test = styled.div`
  background: ${opacify('#FFFFFF', 0.5)};
  color: ${opacify('rgba(0, 0, 0, 0.5)', 0.2)};
`;
```

### transparentize
+ color [hex, rgb, or rgba format]
+ adjustment [how much more transparent, from 0-none to 1-fully transparent]
```javascript
const Test = styled.div`
  background: ${transparentize('#FFFFFF', 0.5)};
  color: ${transparentize('rgba(0, 0, 0, 0.7)', 0.4)};
`;
```

### flex
Save a few lines with the most common flex attributes
+ flex-direction [row, column, row-reverse, etc]
+ align-items [center, flex-start, etc]
+ justify-content [center, space-between, etc]
```javascript
const Test = styled.div`
  ${flex('row', 'center', 'flex-start')}
`;
```

### grid
Save a few lines with the most common grid configuration
+ grid-columns [number, which translates to "repeat(number, 1fr)"]
+ grid-col-gap [string or number (converted to rems)]
+ grid-row-gap [optional string or number (converted to rems), defaults to the given column gap]
```javascript
const TestNumbers = styled.div`
  ${grid(4, 8, 16)}
`;
const TestStrings = styled.div`
  ${grid(4, '8px', '16px')}
`;
```

### position
+ position ["absolute", "fixed", "relative", etc]
+ top [required string or number (converted to rems)]
+ right [optional string or number (converted to rems), defaults to top]
+ bottom [optional string or number (converted to rems), defaults to top]
+ left [optional string or number (converted to rems), defaults to right or top]
```javascript
const TestNumbers = styled.div`
  ${position('absolute', 0, 16, 32, 48)}
`;
const TestStrings = styled.div`
  ${position('absolute', '0', '16px', '32px', '48px')}
`;
```
Also works the same as normal CSS shorthand (the same order as border, margin, and padding)
```javascript
const TestAll = styled.div`
  // top/bottom/left/right 16
  ${position('fixed', 16)}
`;
const TestXY = styled.div`
  // top/bottom 0, left/right 16
  ${position('fixed', 0, 16)}
`;
const TestShort = styled.div`
  // top 0, left/right 16, bottom 32
  ${position('fixed', 0, 16, 32)}
`;
```