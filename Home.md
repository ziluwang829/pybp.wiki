Welcome to the pybp wiki!

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tab Panel Example</title>
    <style>
        .tab-container {
            display: flex;
            cursor: pointer;
        }
        .tab {
            padding: 10px 20px;
            border: 1px solid #ccc;
            border-bottom: none;
            background-color: #f1f1f1;
        }
        .tab.active {
            background-color: #fff;
            border-top: 2px solid #007bff;
        }
        .tab-content {
            padding: 20px;
            border: 1px solid #ccc;
            border-top: none;
        }
    </style>
</head>
<body>

<div class="tab-container">
    <div class="tab active" onclick="switchTab('tab1')">Tab 1</div>
    <div class="tab" onclick="switchTab('tab2')">Tab 2</div>
</div>

<div class="tab-content" id="tab1-content">
    This is the content for Tab 1.
</div>
<div class="tab-content" id="tab2-content" style="display: none;">
    This is the content for Tab 2.
</div>

<script>
    function switchTab(tabId) {
        // Hide all tab contents
        document.getElementById('tab1-content').style.display = 'none';
        document.getElementById('tab2-content').style.display = 'none';

        // Remove active class from all tabs
        var tabs = document.getElementsByClassName('tab');
        for (var i = 0; i < tabs.length; i++) {
            tabs[i].classList.remove('active');
        }

        // Show the selected tab content
        document.getElementById(tabId + '-content').style.display = 'block';

        // Add active class to the selected tab
        event.currentTarget.classList.add('active');
    }
</script>

</body>
</html>
