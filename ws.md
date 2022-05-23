```Python
void Calculator::on_button_sin_clicked()
    bool ok;
    double input = QInputDialog::getDouble(this,"sin函数","输入sin函数中的数值",0.0,-2147483647,2147483647,1,&ok);
    if(!ok)return;
    double res = sin(input);
    if(put_ctrl.new_put == "0")
    {
        put_ctrl.new_put = QString::number(res);
        put_ctrl.update_flag = 1;
    }
    else
        put_ctrl.new_put += QString::number(res);
    ui->lineEdit_2->setText(put_ctrl.new_put);
}
void Calculator::on_button_cos_clicked()
    bool ok;
    double input = QInputDialog::getDouble(this,"cos函数","输入cos函数中的数值",0.0,-2147483647,2147483647,1,&ok);
    if(!ok)return;
    double res = cos(input);
    if(put_ctrl.new_put == "0")
    {
        put_ctrl.new_put = QString::number(res);
        put_ctrl.update_flag = 1;
    }
    else
        put_ctrl.new_put += QString::number(res);
    ui->lineEdit_2->setText(put_ctrl.new_put);
}
void Calculator::on_button_tan_clicked()
    bool ok;
    double input = QInputDialog::getDouble(this,"tan函数","输入tan函数中的数值",0.0,-2147483647,2147483647,1,&ok);
    if(!ok)return;
    double res = tan(input);
    if(put_ctrl.new_put == "0")
    {
        put_ctrl.new_put = QString::number(res);
        put_ctrl.update_flag = 1;
    }
    else
        put_ctrl.new_put += QString::number(res);
    ui->lineEdit_2->setText(put_ctrl.new_put);
}
void Calculator::on_button_arcsin_clicked()
    bool ok;
    double input = QInputDialog::getDouble(this,"arcsin函数","输入arcsin函数中的数值",0.0,-2147483647,2147483647,1,&ok);
    if(!ok)return;
    double res = arcsin(input);
    if(put_ctrl.new_put == "0")
    {
        put_ctrl.new_put = QString::number(res);
        put_ctrl.update_flag = 1;
    }
    else
        put_ctrl.new_put += QString::number(res);
    ui->lineEdit_2->setText(put_ctrl.new_put);
}
void Calculator::on_button_arccos_clicked()
    bool ok;
    double input = QInputDialog::getDouble(this,"arccos函数","输入arccos函数中的数值",0.0,-2147483647,2147483647,1,&ok);
    if(!ok)return;
    double res = arccos(input);
    if(put_ctrl.new_put == "0")
    {
        put_ctrl.new_put = QString::number(res);
        put_ctrl.update_flag = 1;
    }
    else
        put_ctrl.new_put += QString::number(res);
    ui->lineEdit_2->setText(put_ctrl.new_put);
}
void Calculator::on_button_arctan_clicked()
    bool ok;
    double input = QInputDialog::getDouble(this,"arctan函数","输入arctan函数中的数值",0.0,-2147483647,2147483647,1,&ok);
    if(!ok)return;
    double res = arctan(input);
    if(put_ctrl.new_put == "0")
    {
        put_ctrl.new_put = QString::number(res);
        put_ctrl.update_flag = 1;
    }
    else
        put_ctrl.new_put += QString::number(res);
    ui->lineEdit_2->setText(put_ctrl.new_put);
}
void Calculator::on_button_log_clicked()
    bool ok;
    double input = QInputDialog::getDouble(this,"log函数","输入log函数中的数值",0.0,-2147483647,2147483647,1,&ok);
    if(!ok)return;
    double res = log(input);
    if(put_ctrl.new_put == "0")
    {
        put_ctrl.new_put = QString::number(res);
        put_ctrl.update_flag = 1;
    }
    else
        put_ctrl.new_put += QString::number(res);
    ui->lineEdit_2->setText(put_ctrl.new_put);
}
void Calculator::on_button_exp_clicked()
    bool ok;
    double input = QInputDialog::getDouble(this,"exp函数","输入exp函数中的数值",0.0,-2147483647,2147483647,1,&ok);
    if(!ok)return;
    double res = exp(input);
    if(put_ctrl.new_put == "0")
    {
        put_ctrl.new_put = QString::number(res);
        put_ctrl.update_flag = 1;
    }
    else
        put_ctrl.new_put += QString::number(res);
    ui->lineEdit_2->setText(put_ctrl.new_put);
}
void Calculator::on_button_sqrt_clicked()
    bool ok;
    double input = QInputDialog::getDouble(this,"sqrt函数","输入sqrt函数中的数值",0.0,-2147483647,2147483647,1,&ok);
    if(!ok)return;
    double res = sqrt(input);
    if(put_ctrl.new_put == "0")
    {
        put_ctrl.new_put = QString::number(res);
        put_ctrl.update_flag = 1;
    }
    else
        put_ctrl.new_put += QString::number(res);
    ui->lineEdit_2->setText(put_ctrl.new_put);
}
void Calculator::on_button_history_clicked()
    bool ok;
    double input = QInputDialog::getDouble(this,"history函数","输入history函数中的数值",0.0,-2147483647,2147483647,1,&ok);
    if(!ok)return;
    double res = history(input);
    if(put_ctrl.new_put == "0")
    {
        put_ctrl.new_put = QString::number(res);
        put_ctrl.update_flag = 1;
    }
    else
        put_ctrl.new_put += QString::number(res);
    ui->lineEdit_2->setText(put_ctrl.new_put);
}
```