Basic Usage
===========
The `<Pagination>` component is a host to the `<PaginationControls>` component and the `pagedDataHandler` function.

```javascript
<Pagination maxRows={12} pageHandler={pageHandler}>
  {(PaginationControls, pagedDataHandler) => (
    <Fragment>
      <PaginationControls></PaginationControls>
      <EnhancedTable
        data={mockData}
        tableClassNames={['base-table']}
        headerClassNames={'base-header'}
        bodyClassNames={'Body-cell'}
        pagedData={pagedDataHandler}
      />
      <PaginationControls>{customButton}</PaginationControls>
    </Fragment>
  )}
</Pagination>
```