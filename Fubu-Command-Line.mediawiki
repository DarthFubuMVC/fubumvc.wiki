# Ideas for Later
1. 'init-pak' should be able to set up a new project
2. 'new' to create an entirely new solution & app
3. 'install-pak' should probably also allow you to use the package name for PackageFile in the uninstall mode
`some code here`

<script src="https://gist.github.com/773757.js?file=Using%20FubuApplication">
</script>

    public interface ISmartGrid
    {
        IEnumerable<EntityDTO> GetProjectedData(PagingOptions page);
        int Count();
        IList<GridColumnDefinition> Columns();
        //JUST HERE FOR ST TESTS.  SEE COMMENT BELOW ABOUT FREAKING OUT.
        DataTable GetTableData(PagingOptions paging);
    }
