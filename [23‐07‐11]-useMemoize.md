# mockClear, mockReset, mockImplementation
```
  const resolver = vi.fn()
  resolver.mockReset()
  resolver.mockImplementation((arg1: number) => `result-${arg1}`)
```
mock 생성 후 reset과 implementation을 해준 이유는?  
https://jestjs.io/docs/mock-function-api#mockfnmockreset

# toHaveBeenNthCalledWith
https://vitest.dev/api/expect.html#tohavebeennthcalledwith

# mockReturnValue
https://vitest.dev/api/mock.html#mockreturnvalue
