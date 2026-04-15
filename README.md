# OAiP-Rudenko_FV-LaboratoryWork_8
<Window x:Class="WpfApp1.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Вариант 26" Height="450" Width="500">
    <Grid Margin="10">
        <Grid.RowDefinitions>
            <RowDefinition Height="*"/>
            <RowDefinition Height="150"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        
        <ListBox x:Name="lbState" Grid.Row="0" Margin="5" FontSize="16"/>

       
        <TextBox x:Name="tbHistory" Grid.Row="1" Margin="5" 
                 IsReadOnly="True" Background="#F2F2F2" 
                 VerticalScrollBarVisibility="Auto" FontSize="14"/>

       
        <TextBox x:Name="tbInput" Grid.Row="2" Margin="5" Height="35" FontSize="16"
                 KeyDown="tbInput_KeyDown"/>
    </Grid>
</Window>

using System;
using System.Collections.Generic;
using System.Windows;
using System.Windows.Input;

namespace WpfApp1
{
    public partial class MainWindow : Window
    {
        
        LinkedList<string> deque = new LinkedList<string>();

        public MainWindow()
        {
            InitializeComponent();
            
            RefreshListBox();
            
            AddToHistory("Готово. Введите команду и нажмите ENTER.");
            AddToHistory("Команды: append слово | prepend слово | remove_first | remove_last");
        }

       
        private void tbInput_KeyDown(object sender, KeyEventArgs e)
        {
           
            if (e.Key == Key.Enter)
            {
                string cmd = tbInput.Text.Trim(); 

                if (cmd != "") 
                {
                    ProcessCommand(cmd); 
                }

                tbInput.Text = ""; 
            }
        }

        
        private void ProcessCommand(string cmd)
        {
            
            string lower = cmd.ToLower();

            
            if (lower.StartsWith("append "))
            {
                
                string word = cmd.Substring(7).Trim();
                if (word == "")
                {
                    AddToHistory(" Ошибка: напишите слово после append");
                    return;
                }
                deque.AddLast(word); 
                AddToHistory(" Добавлено в конец: " + word);
            }
            
            else if (lower.StartsWith("prepend "))
            {
               
                string word = cmd.Substring(8).Trim();
                if (word == "")
                {
                    AddToHistory(" Ошибка: напишите слово после prepend");
                    return;
                }
                deque.AddFirst(word); 
                AddToHistory(" Добавлено в начало: " + word);
            }
          
            else if (lower == "remove_first")
            {
                if (deque.Count == 0) 
                {
                    AddToHistory(" Ошибка: список пуст!");
                }
                else
                {
                    string val = deque.First.Value; 
                    deque.RemoveFirst();            
                    AddToHistory(" Удалено из начала: " + val);
                }
            }
           
            else if (lower == "remove_last")
            {
                if (deque.Count == 0) 
                {
                    AddToHistory(" Ошибка: список пуст!");
                }
                else
                {
                    string val = deque.Last.Value; 
                    deque.RemoveLast();             
                    AddToHistory(" Удалено с конца: " + val);
                }
            }
           
            else
            {
                AddToHistory(" Ошибка: такой команды нет. Проверьте ввод.");
            }

            
            RefreshListBox();
        }

        
        private void RefreshListBox()
        {
            lbState.Items.Clear(); 

            
            foreach (string s in deque)
            {
                lbState.Items.Add(s);
            }

            
            lbState.Items.Add("------------------");
            lbState.Items.Add("Всего слов: " + deque.Count);
        }

        
        private void AddToHistory(string msg)
        {
            tbHistory.Text += msg + "\r\n"; 
            tbHistory.ScrollToEnd();        
        }
    }
}
